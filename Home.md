Code-only GraphQL schema generation for Kotlin.

Most GraphQL libraries for the JVM require developers to maintain two sources of truth for their GraphQL API, the schema and the corresponding code (data fetchers and types). Given the similarities between Kotlin and GraphQL, such as the ability to define nullable/non-nullable types, a schema should be able to be generated from Kotlin code without any separate schema specification. `graphql-kotlin` builds upon `graphql-java` to allow code-only GraphQL services to be built.

If you encounter any problems using this library please open up a new [Issue](https://github.com/ExpediaDotCom/graphql-kotlin/issues)


***

Additional resources
* [GraphQL](https://graphql.org/)
* [graphql-java](https://graphql-java.readthedocs.io/en/latest/).