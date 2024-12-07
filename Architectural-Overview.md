# Backend Overview:
At its core, Site-Ready's backend code base is split into three sections: the App-side Backend, the Server-side Backend, and a Shared resource dependency for entities, utilizing inheritance principles to minimize the number of unique properties and code present on specific data entities.
Additionally, this codebase heavily uses dependency injection on both the app and the Server sides. If a class requires a resource from outside its own file, it is provided via dependency injection, which is set in both the Server and App's initial start-up.

At a base level, the architecture for Data Entites is as follows. All entities extend the Entity Class.

Worksite Entities are the top-level data entity in terms of data relationships. They have one-to-many relationships with child Checklist Entities. 

Checklist Entities are the next level. They represent a checklist in its entirety. It has a one-to-many relationship with child Checklist Day Entities, though it will only ever have one checklist day entity for any given date. 

Checklist Day Entities are the next level. They represent a specific day of a checklist. From a user display standpoint, they have a unique many-to-many relationship with child item entities but a one-to-many relationship from a data storage standpoint. Items are stored in a map, with categories used as keys for lists of items. A checklist day will only every be truly tied to an Item entity if that item was edited/saved on that day.

Item Entities are the final level. As mentioned before, they have a many-to-many relationship with Checklist Day entities. An item from chronologically prior checklist days in a checklist will be displayed on subsequent checklist days unless a more recent version of that item is present. 

Units also exist partially outside this hierarchy. Items have a single Unit parent, but Units are mostly static Entities and simply just connect an ID to a display string. 


## Shared:
The Shared dependency contains base setups and interfaces for an Entity data object and base extensions for all major data entities, such as Users, Units, Worksites, Checklists and Checklist Days, and Items. This base entity contains the basic properties and methods, such as IDs, names, checksum methods, constructor methods, and JSON formats (Two specific methods are actually provided for JSON formats, one for internal use within the App or Server, and one used when creating JSON strings to send to the App or Server that obscures certain properties). All specific Data Types are designed to extend fully off this Entity Data object, with most constructor or checksum methods simply adding onto the base constructors and methods present on the Entity class, rather than replacing it. As such, all constructor methods will, at some point, call the base constructor for the Entity class. Entities also use factories to parse entities from JSON strings. These factories work in the same way as the Entities described above and are contained in the same class files, though as a different class.

In the same vein, a base Cache entity framework also exists in the Shared dependency. Caches are designed to work with any data object extending the Entity class, with all necessary methods and properties the cache requires being present on the Entity Data Object. The Cache provides Get Methods, store methods, and delete methods. These methods are also all appropriately read-write locked as necessary. Load methods are not implemented by these base classes, but are instead provided as parameters to the requisite methods. The Server and App load missing entities differently and thus require different implementations. 

The caches use a localStorage implementation, which is currently just a hashmap that stores JSON strings mapped to the entity's ID. Specific libraries were originally used, but we failed to find a simple system that worked with both Dart and Flutter, so we created our own version. This does mean that all caches technically use the same base storage, so preset ID prefixes (which are then applied to the keys) are used to filter out results.

Additionally, we aimed to avoid using string literals throughout the code and instead collected them in a file called app_strings.dart in the Shared dependency. These include ID templates, constants such as web ports, and API paths.

As mentioned before, the Shared dependency just provides the base classes for Caches and Entities. The app and Server sides then extend these entities in their own codebase to provide App or server-specific functionality.

## Server:
For the Server, specific Entity data types provide no additional functionality, though extension classes are used in case this fact changes in the future.
Caches, however, do have unique setups. Due to the developmental nature of this app, Load methods are actually just fake implementations, to be replaced with a database call in the future when a database is implemented. The Caches present on the Server are extensions of a CacheService class which extends the base cache class. Specific Caches are present for all entities except Users, as the Users functionality is currently only a temporary implementation. Additionally, Checklists and Checklist Days are present in the same file, due to poor early planning. These caches are, for the most part, identical, just with slightly different input parameters specific to the entity the Cache works with.

The Server also has a similar inheritance setup for its API handlers. A base handler class exists (which can work with any cache and entity extending the Entity Class), which is then extended for each entity type, providing a few unique API calls typically for more focused functionality relating to retrieving groups of entities based on a parent entity.

## App:
Similar to the Server implementation, most Entities are simply local extensions of the base entities provided by the Shared dependency, though Checklists and Checklist days have some unique logic.
Like the Server, the Caches are extensions of a CacheService class, which extends the base cache class. However, this setup has functional loading methods that load from the server or from a local file if necessary. Full checking for which is the most up to date version is also performed here.

### Change Manager
The main interaction between UI Appside and Backend Appside is the ChangeManager. The ChangeManager acts as a collection of methods for the UI to interact with data appropriately. The ChangeManager is set as a dependency and injected into the app wherever necessary. Its methods can be broken roughly into four separate categories, with a few unique methods.  
#### Entity Creation.
Creating a new entity is simple. They are created as blank slates and given a Temp ID (the ID is based on a set of entity-specific prefixes set in App_Strings and the current date and time. They are marked as Temp with an additional prefix.) These entities are stored in the cache but not on the Server yet, and are returned to the Front End.
Items have a unique method of creation, which is only called within the Change Manager. By providing an item, a duplicate of that item is made with a new ID, and the previous Item's ID is used as a parent ID. This allows us to create items only as necessary. More on how this works in the Updated section. 

#### Entity Retrieval
Entity retrieval is a set of specific methods that retrieve data from the caches according to specific requirements, typically all child entities under a parent. The Front End avoids directly interacting with the Caches, so these methods are mostly what would be expected. However, Items and Checklist Days have very unique setups. For Checklist Days, we avoid creating a temporary Checklist day for each day the user navigates to, and instead return to them the closest previous checklist day. In the event this entity is updated, specific logic is run, which is explained in the next section. 

Item entities are gathered by category. Items across all checklist days on a checklist before and including a given checklist day, are gathered into a list of IDs. Items have parent IDs, which correspond to other items on prior checklist days. Any Item with an ID present as a parent ID is filtered out, as the item that has it as a parent ID is a more up-to-date version. This list of IDs is then returned to the front end.  

#### Entity Update
To update an Entity, Front End sends the updated Entity (along with a few additional entities or data values) to the Change Manager. 
This triggers a set of checks to see if the entity should actually be updated. If so, the Entity is then checked for a temporary ID. If so, the following general logic chain ensues. The entity's parent is checked for a temporary ID. If so, that parent Entity is actually updated first, to ensure that the parent entity exists on the Server side. This can potentially chain up from Item all the way to Worksite, with the checklist and checklist day being updated along the way. Once this chain has finished, the entity updates its date-updated parameter, sends the entity to the server, and then updates its temporary ID to its new actual ID on all parent or child entities. It is then stored in the local file system. If the ID is not temporary, it just updates the date Updated parameter, then updates the server and the local file storage. 

CHECKLIST DAY SPECIFIC INFORMATION:
As mentioned above, checklist days are not created for days without checklist days. Instead, the most recent prior checklist day is returned. So when that checklist day is updated on a different date, we create a duplicate of that checklist day, update the date, and save that checklist day.

ITEM SPECIFIC INFORMATION:
Similar to Checklist days, Items updated on days that are not their original parent Checklist days are instead copied as explained in Entity Creation. These items are then saved onto the Checklist day as normal.

#### Entity Deletion
Entity Deletion is not fully present on the Frontside of the App, but deletion algorithms are implemented on the back side of the App. The entity is passed to the change manager (along with any necessary additional Entities or data values), which is then deleted on the server if it is a non-temporary ID and then removed from local storage, files, and its ID removed from any parent objects. Any child objects of the Entity are also deleted in a cascade chain down. (So deleting a worksite will delete all its checklists, their days, and their items.) If an item cannot be deleted due to a lack of connection with the Server, then it is instead flagged for deletion when the server can reconnect with the App.

### Data Export
Currently, Site-Ready provides a simple CSV export of all checklists on a worksite. Items are provided as rows, with additional data from the checklist day, checklist, and worksite added to the rows as necessary. 

### File Storage
Finally, the App backend has file storage integrated, using JSON files containing JSON string versions of entities, with one file per Cache. However, due to bugs, this is not actually loaded into the app on startup and is only loaded when it provides a more up-to-date version of the item.

### Data Sync:
The Data Sync is a background process connecting all App instances with the Server instance. It runs every 10 seconds on the app (with unique implementations depending on the platform run. Currently, mobile platforms are not fully supported, due to us focusing on the Windows and web platforms for this demo MVP), but this duration is set in App_Strings in the Shared resource.

The Data sync is actually a very simple process. An app instance sends a list of its current keys (entity IDs, with all temp ids filtered out) in its relevant caches to the Server, which returns checksums for the versions of those entities on the Server side. Checksum logic is implemented in the base Entity class and uses an FNV-1a hash algorithm provided by Chat GPT. Checksums are compared for each entity. Any Checksum that does not match flags that entity for review. When that entity is next retrieved from the cache, it instead triggers logic that receives the Server entity and compares it to the App side entity. The entity with the more recent date-updated property is considered the correct version and updated in the App or Server appropriately. The Units Cache has some unique logic that triggers this update immediately during the Data Sync process due to how Units are stored by the APP, but this functionality is currently disabled as Units cannot currently be changed in any way requiring a data sync. 