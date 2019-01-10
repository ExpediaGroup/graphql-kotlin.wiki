You may have top level functions that return an asynchronous object, like `CompletableFuture`. `graphql-kotlin` has built-in a hook which by default will unwrap a `CompletableFuture` and use the inner class as the return type in the schema. If you use a different monad type, like `Observable` from [RxJava](https://github.com/ReactiveX/RxJava), you just have to provide the logic in `SchemaGeneratorHooks.willResolveMonad` to unwrap it and return the inner class.


For example, this Kotlin code

```kotlin
data class User(val id: String, val name: String)

class Query {
    fun getUser(id: String): CompletableFuture<User> {
        // Your logic to get data asynchronously
    }
}
```

will produce the following schema

```graphql

schema {
  query: TopLevelQuery
}

type TopLevelQuery {
  getUser(id: String!): User
}

type User {
  id: String!
  name: String!
}
```