erweiterte for-Schleife:

```java
List<String> myList = ...;
for (String elem : myList) {
    // actual statement
}
```

ist aber nur syntaktischer Zucker für:

```java
List<String> myList = ...;
for (Iterator<String> iter = myList.iterator(); iter.hasNext(); ) {
    String elem = iter.next();
    // actual statement
}

```

Analog dazu mit einer `while`-Schleife unter Anwendung von Polymorphie:

```java
final Iterable<String> myList = ...;
final Iterator<Book> iterator = myList.iterator();
while (iterator.hasNext()) {
    final String elem = iterator.next();
    // Actual statement
}
```