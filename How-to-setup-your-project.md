# Gradle based project

## Groovy DSL

```groovy
plugins {
    ...

    id "nu.studer.jooq" version "5.2"

    ...

}

...

jooq {
    // use jOOQ version defined in Spring Boot
    version = '3.14.4'
    edition = JooqEdition.OSS

    configurations {
        main {
            generationTool {
                logging = org.jooq.meta.jaxb.Logging.INFO
                jdbc {
                    driver = 'org.h2.Driver'
                    url = 'jdbc:h2:~/test;AUTO_SERVER=TRUE'
                    user = 'sa'
                    password = ''
                }
                generator {
                    name = 'org.jooq.codegen.DefaultGenerator'
                    database {
                        name = 'org.jooq.meta.h2.H2Database'
                        includes = '.*'
                        excludes = ''
                    }
                    target {
                        packageName = 'com.example'
                        directory = "${project.buildDir}/generated/jooq"
                    }
                    strategy.name = "org.jooq.codegen.DefaultGeneratorStrategy" // or KDomainGenerator if Kotlin code should be generated
                    isNullableAnnotation = true
                    isNonnullAnnotation = true
                    isValidationAnnotations = true
                    isDeprecated = false
                    isRecords = true
                    isImmutablePojos = true
                }
            }
        }
    }
}
```

## Kotlin DSL

```kotlin
plugins {
    ...

    id("nu.studer.jooq") version "5.2"

    ...
}

...

jooq {
    version.set("3.14.4")
    edition.set(nu.studer.gradle.jooq.JooqEdition.OSS)

    configurations {
        create("main") {
            jooqConfiguration.apply {
                generateSchemaSourceOnCompilation.set(false)
                logging = org.jooq.meta.jaxb.Logging.INFO
                jdbc.apply {
                    driver = "org.h2.Driver"
                    url = "jdbc:h2:~/test;AUTO_SERVER=TRUE"
                    user = "sa"
                    password = ""
                }
                generator.apply {
                    name = "xyz.chrisime.crood.codegen.DomainGenerator" // or KDomainGenerator if Kotlin code should be generated
                    strategy.name = "xyz.chrisime.crood.codegen.DomainGeneratorStrategy"
                    database.apply {
                        name = "org.jooq.meta.h2.H2Database"
                        includes = ".*"
                        excludes = ""
                    }
                    target.apply {
                        packageName = "com.example"
                        directory = "${project.buildDir}/generated/jooq"
                    }
                    generate.apply {
                        isNullableAnnotation = true
                        isNonnullAnnotation = true
                        isValidationAnnotations = true
                        isDeprecated = false
                        isRecords = true
                        isImmutablePojos = true
                    }
                }
            }
        }
    }
}
```

# Maven based project
You can find more information [here](https://www.jooq.org/doc/latest/manual/code-generation/codegen-maven/).
