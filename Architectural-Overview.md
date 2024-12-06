# Backend Overview:
At its core, Site-Ready's backend code base is split into three sections: the App-side Backend, the Server-side Backend, and a Shared resource dependency for entities, utilizing inheritance principles to minimize the number of unique properties and code present on specific data entities.
Additionally, this codebase heavily uses dependency injection on both the app and the Server sides. If a class requires a resource from outside its own file, it is provided via dependency injection, which is set in both the Server and App's initial start-up.

## Shared:
The Shared dependency contains base setups and interfaces for an Entity data object and base extensions for all major data entities, such as Users, Units, Worksites, Checklists and Checklist Days, and Items. This base entity contains the basic properties and methods, such as IDs, names, checksum methods, constructor methods, and JSON formats. All specific Data Types are designed to extend fully off this Entity Data object, with most constructor or checksum methods simply adding onto the base constructors and methods present on the Entity class, rather than replacing it. As such, all constructor methods will, at some point, call the base constructor for the Entity class. Entities also use factories to parse entities from JSON strings. These factories work in the same way as the Entities described above, and are contained in the same class files, though as a different class.

In the same vein, a base Cache entity framework also exists in the Shared dependency. Caches are designed to work with any data object extending the Entity class, with all necessary methods and properties the cache requires being present on the Entity Data Object. The Cache provides Get Methods, store methods, and delete methods. These methods are also all appropriately read-write locked as necessary. Load methods are not implemented by these base classes, but are instead provided as parameters to the requisite methods. The Server and App load missing entities differently and thus require different implementations. 

The caches use a localStorage implementation, which is currently just a hashmap that stores JSON strings mapped to the entity's ID. Specific libraries were originally used, but we failed to find a simple system that worked with both Dart and Flutter, so we created our own version.

Additionally, we aimed to avoid using string literals throughout the code and instead collected them in a file called app_strings.dart in the Shared dependency. These include ID templates, constants such as web ports, and API paths.

As mentioned before, the Shared dependency just provides the base classes for Caches and Entities. App and Server side both then extend these entities in their own codebase to provide App or Server specific functionality.

## Server:

## App:
Temp IDS

## Data Sync: