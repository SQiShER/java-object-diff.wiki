> Notice: This document describes the general design of the current master version (0.90.0-SNAPSHOT). That design differs vastly from the one of the current release version (0.13.1).

# The anatomy of java-object-diff

## ObjectDifferBuilder

The `ObjectDifferBuilder` is the entry point of every diffing operation. It acts as a factory to get hold of an actual `ObjectDiffer` instance and exposes a powerful configuration API in order to customize its behavior to suit your needs.

### ReturnableNodeConfiguration

Allows to exclude nodes from being added to the object graph based on criteria that are only known after the diff for the affected node and all its children has been determined.

Currently it is only possible to configure returnability based on the state (_added_, _changed_, _untouched_, etc.) of the `DiffNode`. But this is just the beginning. Nothing speaks against adding more powerful options. It would be nice for example to be able to pass some kind of matcher to determine returnability based on dynamic criteria at runtime.

### IntrospectionConfiguration

Allows to replace the default bean introspector with a custom implementation. The default introspector internally uses the `java.beans.Introspector` which has some limitations. The most important one being that it only operates on getters and setters. In case field introspection is needed a custom introspector must be used. An introspector can be set as global default or on a per-property basis. It is also possible to turn off introspection for specific properties in which case they will simply be compared via `equals` method.


### CircularReferenceConfiguration
TODO
### InclusionConfiguration
TODO
### ComparisonConfiguration
TODO
### CategoryConfiguration
TODO
## de.danielbechler.diff.ObjectDiffer
TODO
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