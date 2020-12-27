# A brief Introduction to CRooD

An easy-to-use CRUD service/repository written in Kotlin and based on [jOOQ](https://jooq.org/). It comes with a customized generator, e.g.
[DomainGenerator](https://github.com/chrisime/CRooD/blob/main/src/main/kotlin/xyz/chrisime/crood/codegen/DomainGenerator.kt)/[KDomainGenerator](https://github.com/chrisime/CRooD/blob/main/src/main/kotlin/xyz/chrisime/crood/codegen/KDomainGenerator.kt) which helps you to avoid writing boiler-plate code. You will never have to manually write data transfer objects or entities again :-)

The operations that [CRUDService](https://github.com/chrisime/CRooD/blob/main/src/main/kotlin/xyz/chrisime/crood/service/CRUDService.kt) provides return so called _Domain_ object which don't contain any jOOQ dependency. That way you can keep your business services free of jOOQ `Record`s. You can also persist any `Domain` object which makes it redundant to first map everything into a `Record` class.

CRooD can both create `Domain` objects in Java and in Kotlin. There's currently no plans to come up with a solution for Scala. Groovy users can easily use the Java variant.

CRooD can be easily [integrated](How-to-setup-your-project) into your current project if it's already based on [jOOQ](https://jooq.org/) and either uses the [Gradle](https://github.com/etiennestuder/gradle-jooq-plugin/) or [Maven](https://www.jooq.org/doc/latest/manual/code-generation/codegen-maven/) plugin. Also have a look at the [examples](Examples).

You can find out more about the generator [here](DomainGenerator).