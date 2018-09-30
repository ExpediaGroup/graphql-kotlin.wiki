Both `kotlin.Array` and `kotlin.collections.List` are automatically mapped to the GraphQL `List` type. Type arguments provided to Kotlin collections are used as the type arguments in the GraphQL `List` type. 

```kotlin
class SimpleQuery {
  fun generateList(): List<Int> {
    // some logic here that generates list
  }
}
```

The above Kotlin class would produce the following GraphQL schema:

```graphql
schema {
  query: TopLevelQuery
}

type TopLevelQuery {
  generateList: [Int!]!
}
```