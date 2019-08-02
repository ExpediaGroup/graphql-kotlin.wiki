Each resolver has a `DataFetchingEnvironment` that can be accessed from graphql-java: https://www.graphql-java.com/documentation/v13/data-fetching/

You can access this info by including the `DataFetchingEnvironment` as one of the arguments to a Kotlin function. This argument will not be included in the schema.

```kotlin

class Query {
    fun printEnvironmentInfo(environment: DataFetchingEnvironment, value: Int): String {
        // Access env data
    }
}
```
This will produce the following schema

```graphql
type Query {
  printEnvironmentInfo: String!
}
```

You can also use this to retrieve arguments and query information from higher up the query chain. You can see a working example in the `graphql-kotlin-spring-example` module:
https://github.com/ExpediaDotCom/graphql-kotlin/blob/d31ae623b43dd379d273d46bff70ee8d4622a7f0/graphql-kotlin-spring-example/src/main/kotlin/com/expedia/graphql/sample/query/EnvironmentQuery.kt#L7

