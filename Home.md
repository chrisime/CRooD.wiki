# CRooD

An easy-to-use CRUD service/repository written in Kotlin and based on [jOOQ](https://jooq.org/) that combined 
with the included [DomainGenerator](https://github.com/chrisime/CRooD/blob/main/src/main/kotlin/xyz/chrisime/crood/codegen/DomainGenerator.kt) helps you to avoid writing boiler-plate code. You will never have to manually write data transfer objects again :-)
The operations that [CRUDService](https://github.com/chrisime/CRooD/blob/main/src/main/kotlin/xyz/chrisime/crood/service/CRUDService.kt) provides return so called `Domain` object which don't contain any jOOQ dependency. That way you can keep your business services free of jOOQ `Record`s. You can also persist any `Domain` object which makes it redundant to first map everything into a `Record` class.

CRooD is easy to integrate into your current project if it's already based on [jOOQ](https://jooq.org/), have a look at the [examples](Examples).

You can find out more about the generator [here](DomainGenerator).

And [this](How to setup your project) is how you setup or modify your project.