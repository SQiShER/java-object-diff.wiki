## Version 0.10.2 (11-Dec-2012)

### Bug Fixes

- Fixed a [bug](https://github.com/SQiShER/java-object-diff/issues/43) that caused `Maps` and `Collections` to be improperly compared in case they were configured to use the equals only comparison strategy

### Improvements

- Major refactoring of most core classes to allow for better extendability and testability
- Increased test coverage
- Added some more code examples
- Upgraded to latest versions of SLF4J, Mockito and TestNG

## Version 0.10.1 (10-Oct-2012)

### Bug Fixes

- Ignored properties will no longer be accessed (regression)

### Improvements

- Starting from this release `java-object-diff` will be available via Maven Central repository

## Version 0.10 (04-Oct-2012)

### Bug Fixes

- `logback.xml` is no longer included in the JAR file

### Features

- It is now possible to retrieve the property graph of added and removed nodes
- Collections and Maps of different types can now be properly compared
- Added configuration option to allow primitive default values to be treated like `null` objects or regular values

### Improvements

- Switched from JUnit to TestNG
- Accessors now have a neat toString representation
- Changed output format of printing visitors a little bit
- The `ADDED` and `REMOVED` state of object nodes is now simply `null` based (default values won't be taken into account anymore)
- Private constructors can now be accessed to determine the default values of primitive properties
- Primitive types are now handled in a more intuitive way