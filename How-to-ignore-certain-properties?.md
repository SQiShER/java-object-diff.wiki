There are two ways to ignore properties. The annotation approach is the preferred way, if you have control over the objects you're working with. If you don't, you can simply use a configuration-based approach.

## Ignoring via Annotation

All you have to do, to ignore a certain property, is to add the ObjectDiffProperty annotation to its Getter:

```java
@ObjectDiffProperty(ignore = true)
public String getPassword()
{
	return password;
}
```

This is very convenient, since it guarantees, that the property will always be ignored, regardless of its position in the object hierarchy.

## Ignoring via Configuration

In order to ignore via configuration, you need to build a property path pointing to the property you want to ignore and pass it to the `withoutProperty` method of the configuration:

```java
final Configuration configuration = new Configuration();
configuration.withoutProperty(PropertyPath.buildWith("password"));
final Node node = ObjectDifferFactory.getInstance(configuration).compare(working, base);
```

This causes the ObjectDiffer to only ignore the property at the given path.

## Example

A working example can be found [here](https://github.com/SQiShER/java-object-diff/blob/master/src/main/java/de/danielbechler/diff/example/IgnoreExample.java).