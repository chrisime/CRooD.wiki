jOOQ's code generator makes it easy to hook into the process of generating either Java, Kotlin or Scala code. This code is one of the foundations of jOOQ's type-safe DSL.

CRooQ uses this generator to build so called `Domain` objects which are practically _JPA_ entities. If you're coming from Hibernate you always had to write these entities which is pretty cumbersome especially if your data model changes over time.
With CRooQ you will never have to write these entities anymore since they are automatically synced with the data model any time you build your project.

I came up with my own generator about 4.5 years ago and so far it has been successfully used by some companies. I now decided to come up with a overhauled version of it that removes some restrictions and bugs. The first generation still had some jOOQ dependencies within the `Domain` objects which was a bad design decision. These dependencies are no longer there.