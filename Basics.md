`toSchema` requires a list of `TopLevelObjectDef` objects for both queries and mutations to be included in the GraphQL schema.

A query type is simply a Kotlin class that specifies *fields*, which can be functions or properties:

```kotlin
class WidgetQuery {
  fun widgetById(id: Int): Widget? {
    // grabs widget from a data source
  } 
}

class SimpleMutation: Mutation {
  fun addToList(entry: String): MutableList<String> {
    // some logic goes here
  }
}
```

will generate:

```graphql
schema {
  query: TopLevelQuery
  mutation: TopLevelMutation
}

type TopLevelQuery {
  widgetById(id: Int!): Widget
}

type TopLevelMutation {
  addToList(entry: String!): [String!]!
}
```

Any `public` functions defined on a query or mutation Kotlin class will be translated into GraphQL fields on the object type. `toSchema` will then recursively apply Kotlin reflection on the specified queries and mutations to generate all remaining object types, their fields, function arguments and enums.