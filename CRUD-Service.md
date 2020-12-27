## Introduction
The service provides basic CRUD operations in order to avoid code duplication. You can find similarities at [Spring Data JDBC](https://spring.io/projects/spring-data-jdbc) or [Micronaut Data](https://micronaut-projects.github.io/micronaut-data/latest/guide/). Spring Data creates queries at runtime and Micronaut Data uses AoT compilation to build queries from methods within special interfaces.
CRooD uses static code which reside in [CRUDService](https://github.com/chrisime/CRooD/blob/main/src/main/kotlin/xyz/chrisime/crood/service/CRUDService.kt). It's less flexible than Spring or Micronaut, but on the other hand you still have full control over the queries that are computed.

## Methods
The service provides various _count_, _fetch_, _find_, _exists_, _create_, _update_ and _delete_ methods.

### _count_
Returns the count by a given condition.

### _fetch*_
Fetches a single column from a table. It can be combined with a condition.

### _find*_
Fetches all columns from a table and returns a `Domain` object. It can be combined with a condition.

### _exists*_
Returns a boolean filtered either by a primary key or a condition.

### _create*_
Created a row based on a given `Domain` or a list of `Domain`s.

### _update*_
**TODO**

### _delete*_
Delete a row either by primary key, condition, or a (list of) `Domain`(s)
