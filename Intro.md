Guava has become indispensable for many Java developers.  Because of its wide adoption, it is forced to be conservative regarding its minimum requirements.

Durian complements Guava with some features which are too spiky for Guava.  Durian requires Java 8 or higher.

JCenter coordinates: `com.diffplug.durian:durian:0.1`.

## Error handling for Java 8 functional interfaces

Java 8's functional interfaces (`Function`, `Supplier`, etc) don't allow checked exceptions.  This means that when you'd like to write `someStream.forEach(SomeMethod::whichThrowsException)`, you have to write

```java
someStream.forEach(obj -> {
    
});

```java
// ERROR: Can't use any method which throws a checked exception as a java.util.function.*
someStream.forEach(SomeMethod::whichThrowsException)
```

With Durian:

```java
// Durian includes several default ErrorHandlers, and it's easy to provide your own
someStream.forEach(ErrorHandler.log().wrap(SomeMethod::whichThrowsException))
```

## Tree streams

Provide a `Function<T, List<T>>`, and Durian can help you iterate over this tree using the Javva 8 Streams api.

```java
TreeStream.breadthFirst(node -> node.getChildren(), node)
.filter(node -> node.getChildren().isEmpty())
.forEach("Leaf node = " + node);
```

## Pattern matching enums

```java
Comparison.compare(newVersion, existingVersion).lesserEqualGreater("Downgrade", "No change", "Upgrade");
```
