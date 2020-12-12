## Java

```java
public class MyTestRepo extends CRUDService<TestRecord, Long, TestDomain> {
    
    private DSLContext dslContext;
    
    public MyTestRepo(DSLContext dslContext) {
        this.dslContext = dslContext;
    }

    // create, update, delete, exists and other methods are now available in a typesafe way
    
}

```

## Kotlin
```kotlin
class MyTestRepo(dslContext: DSLContext): CRUDService<TestRecord, Long, TestDomain>(dslContext) {
    // create, update, delete, exists and other methods are now available in a typesafe way
}
```