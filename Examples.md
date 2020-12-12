## Java

```java
public class MyTestRepo extends CRUDService<TestRecord, Long, TestDomain> {
    
    private DSLContext dslContext;
    
    public MyTestRepo(DSLContext dslContext) {
        this.dslContext = dslContext;
    }

    // create, update, delete, exists and other methods are now available in a typesafe way

    public TestDomain findByNameWhereIsActive(String name) {
        return fetchOptionalWhere(TEST.NAME, TEST.NAME::isActive).orElseThrow(() -> new NotFoundException(name + " not found"));
    }
    
}

```

## Kotlin
```kotlin
class MyTestRepo(dslContext: DSLContext): CRUDService<TestRecord, Long, TestDomain>(dslContext) {

    // create, update, delete, exists and other methods are now available in a typesafe way

    fun findByNameWhereIsActive(name: String): TestDomain {
        return fetchOneWhere(TEST.NAME) {
            TEST.NAME.isActive()
        } ?: throw NotFoundException("$name not found")
    }

}
```