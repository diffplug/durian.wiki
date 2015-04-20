![Durian](durian.svg)

Guava has become indispensable for many Java developers.  Because of its wide adoption, it is forced to be conservative regarding its minimum requirements.

Durian complements Guava with some features which are too spiky for Guava.  Durian requires Java 8 or higher.

JCenter coordinates: `com.diffplug.durian:durian:0.1`.

## Error handling for Java 8 functional interfaces

Java 8's functional interfaces (`Function`, `Supplier`, etc) don't allow checked exceptions.  This means that when you'd like to write `someStream.forEach(SomeMethod::whichThrowsException)`, you have to write

```java
someStream.forEach(obj -> {
    try {
        SomeMethod.whichThrowsException();
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
});
```

Durian adds the `ErrorHandler` class, which allows us to write `someStream.forEach(ErrorHandler.asRuntime().wrap(SomeMethod::whichThrowsException))`.

Durian provides other handlers as well, such as `log`, `ignore`, and `dialog`.

## Tree streams

Provide a `Function<T, List<T>>`, and Durian can help you iterate over this tree using the Java 8 Streams api.

```java
TreeStream.breadthFirst(node -> node.getChildren(), node)
.filter(node -> node.getChildren().isEmpty())
.forEach("Leaf node = " + node);
```

## Pattern matching enums

```java
Comparison.compare(newVersion, existingVersion).lesserEqualGreater("Downgrade", "No change", "Upgrade");
```
