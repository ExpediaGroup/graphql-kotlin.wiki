Method arguments are automatically exposed as part of the arguments to the corresponding GraphQL fields.

```kotlin
class SimpleQuery{

  @GraphQLDescription("performs some operation")
  fun doSomething(@GraphQLDescription("super important value") value: Int): Boolean = true
}
```

The above Kotlin code will generate following GraphQL schema:

```graphql
type TopLevelQuery {
  """performs some operation"""
  doSomething(
    """super important value"""
    value: Int!
  ): Boolean!
}
```

This behavior is true for all arguments except for the GraphQL context objects. See section below for detailed information about `@GraphQLContext`.