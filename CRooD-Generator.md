The generator is heavily based on jOOQ's `JavaGenerator` and unfortunately contains some copy&paste code. It creates immutable POJOs which is a design-decision. Currently, it supports Java and Kotlin. There's no plans to support Scala but you can create a pull request.

## What's being generated
### Java
* Copy constructor
* Secondary constructor containing all column names from a table (excluding attributes for optimistic locking)
* Getter methods (excluding those for optimistic locking)
* Annotations
  * Java Constraint (like `@NotNull` or `@Size` for `varchar` columns)
  * (Non) Nullable
  * Transient for optimistic locking columns and primary keys (this is not configurable)
* `toString()` method (configurable)
* `equals()` and `hashCode()` methods (configurable)

### Kotlin
* Primary constructor containing all column names from a table
* Annotations
  * Java Constraint (like `@NotNull` or `@Size` for `varchar` columns)
  * Transient for optimistic locking columns (this is not configurable)
* `toString()` method (configurable)

## Reason for @Transient
I thought about this for a long and the reason why there's a `@Transient` annotation for optimistic locking and primary key columns is that those fields should not be exposed to a client (i.e. the frontend). Jackson for instance ignores those fields during the serialization process. There' also no way to set the version field (in Java; still needs to be done in Kotlin) because jOOQ already handles optimistic locking.
