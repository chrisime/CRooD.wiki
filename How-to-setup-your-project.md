# Gradle based project

## Groovy DSL

_TODO_

## Kotlin DSL


```kotlin
jooq {
    version.set("3.14.4")
    edition.set(nu.studer.gradle.jooq.JooqEdition.OSS)

    configurations {
        create("main") {
            jooqConfiguration.apply {
                generateSchemaSourceOnCompilation.set(false)
                logging = org.jooq.meta.jaxb.Logging.INFO
                jdbc.apply {
                    driver = "org.postgresql.Driver"
                    url = "jdbc:postgresql://localhost/shopping_list"
                    user = "user"
                    password = "password"
                }
                generator.apply {
                    name = "xyz.chrisime.crood.codegen.DomainGenerator"
                    strategy.name = "xyz.chrisime.crood.codegen.DomainGeneratorStrategy"
                    database.apply {
                        name = "org.jooq.meta.postgres.PostgresDatabase"
                        inputSchema = "public"
                    }
                    generate.apply {
                        isNullableAnnotation = true
                        isNonnullAnnotation = true
                        isValidationAnnotations = true
                        isDeprecated = false
                        isRecords = true
                        isImmutablePojos = true
                        isFluentSetters = false
                    }
                    target.apply {
                        packageName = "com.github.chrisime"
                        directory = "${project.buildDir}/generated/jooq"
                    }
                }
            }
        }
    }
}
```

# Maven based project

_TODO_