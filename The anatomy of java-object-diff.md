> Notice: This document describes the general design of the current master version (0.90.0-SNAPSHOT). That design differs vastly from the one of the current release version (0.13.1).

## ObjectDifferBuilder

The `ObjectDifferBuilder` is the entry point of every diffing operation. It acts as a factory to get hold of an actual `ObjectDiffer` instance and exposes a powerful configuration API in order to customize its behavior to suit your needs.

### Configuration API

The following sections describes the different parts of the configuration API.

#### ReturnableNodeConfiguration

Allows to exclude nodes from being added to the object graph based on criteria that are only known after the diff for the affected node and all its children has been determined.

Currently it is only possible to configure returnability based on the state (_added_, _changed_, _untouched_, etc.) of the `DiffNode`. But this is just the beginning. Nothing speaks against adding more powerful options. It would be nice for example to be able to pass some kind of matcher to determine returnability based on dynamic criteria at runtime.

#### IntrospectionConfiguration

Allows to replace the default bean introspector with a custom implementation. The default introspector internally uses the `java.beans.Introspector` which has some limitations. The most important one being that it only operates on getters and setters. In case field introspection is needed a custom introspector must be used. An introspector can be set as global default or on a per-property basis. It is also possible to turn off introspection for specific properties in which case they will simply be compared via `equals` method.

#### CircularReferenceConfiguration

Allows to define how the circular reference detector compares object instances. By default it uses the equality operator (`==`) which should be fine in mose cases. 

When dealing with object models that return copies of its properties on every access, it's possible to end up in infinite loops, because even though the objects may look the same, they would be different instances. In those cases it is possible to switch the instance detection mode to use the equals method instead of the equality operator. This way objects will be considered to be "the same" whenever `equals` returns `true`.

This configuration interface also allows to register a custom handler for exception thrown, whenever a circular reference is detected. The default handler simply logs a warning.

#### InclusionConfiguration

Allows to in- or exclude nodes based on property name, object type, category or location in the object graph. Excluded nodes will not be compared, to make sure their accessors won't get called. This is useful in cases where getters could throw exceptions under certain conditions or when certain accessors are expensive to call or simply not relevant for the use-case. 

In combination with categories this allows to define sub-sets of properties, in order to compare only relevant parts of an object (e.g. exclude all properties marked as _metadata_.)

#### ComparisonConfiguration

Allows to configure the way objects are compared. Sometimes introspection is just not the way to go. Let it be for performance reasons or simply because the object doesn't expose any useful properties. In those cases it's possible to define alternative comparison strategies, like using the equals method, a comparator or even a custom strategy. These settings can be made for specific nodes or entire types.

#### CategoryConfiguration
TODO

## de.danielbechler.diff.ObjectDiffer

Not much to say here. It is created by the `ObjectDifferBuilder`, takes two objects to compare and eventually returns a `DiffNode` containing the entire object graph. It is thread-safe and can be safely reused.

## de.danielbechler.diff.DiffNode

* Center-piece
* Represents the object graph
* Holds all informations about a change
* Can be used to access values
* Can be located via NodePath
* Can be traversed via Visitor
* Can be queried for change information
* Exposes additional information about bean properties
	* Annotations, Type, ...

## de.danielbechler.diff.DiffNode.Visitor
TODO
## de.danielbechler.diff.NodePath
TODO
## de.danielbechler.diff.Element
TODO
## de.danielbechler.diff.Accessor
TODO
## de.danielbechler.diff.Instances
TODO