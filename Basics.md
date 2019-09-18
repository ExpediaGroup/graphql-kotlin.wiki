`graphql-kotlin-schema-generator` exposes a function, `toSchema`. You can see the current implementation in [toSchema.kt](https://github.com/ExpediaGroup/graphql-kotlin/blob/master/graphql-kotlin-schema-generator/src/main/kotlin/com/expediagroup/graphql/toSchema.kt).

`toSchema` requires a list of objects for queries and mutations to be included in the GraphQL schema.

A query type is simply a Kotlin class that specifies **fields**, which can be functions or properties:

```kotlin
data class Widget(val id: Int, val value: String)

class WidgetQuery {
  fun widgetById(id: Int): Widget? {
    // grabs widget from a data source
  } 
}

class WidgetMutation {
  fun saveWidget(value: String): Widget {
    // some logic goes here
  }
}

val widgetQuery = WidgetQuery()
val widgetMutation = WidgetMutation()
val schema = toSchema(
  config = yourCustomConfig()
  queries = listOf(TopLevelObject(widgetQuery)),
  mutations = listOf(TopLevelObject(widgetMutation))
)
```

will generate:

```graphql
schema {
  query: Query
  mutation: Mutation
}

type Query {
  widgetById(id: Int!): Widget
}

type Mutation {
  saveWidget(value: String!): Widget!
}

type Widget {
  id: Int!
  value: String!
}
```

Any `public` functions defined on a query or mutation Kotlin class will be translated into GraphQL fields on the object type. `toSchema` will then recursively apply Kotlin reflection on the specified queries and mutations to generate all remaining object types, their properties, functions, and function arguments.