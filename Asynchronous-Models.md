You may have top level functions that return an asynchronous object, like `CompletableFuture`. `graphql-kotlin-schema-generator` has built-in a hook which by default will unwrap a `CompletableFuture` and use the inner class as the return type in the schema. If you use a different monad type, like `Observable` from [RxJava](https://github.com/ReactiveX/RxJava), you just have to provide the logic in `SchemaGeneratorHooks.willResolveMonad` to unwrap it and return the inner class.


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
  query: Query
}

type Query {
  getUser(id: String!): User
}

type User {
  id: String!
  name: String!
}
```

If you want to use RxJava, Spring Webflux, or any other custom async wrapper, you can use the hooks like in our [unit tests](https://github.com/ExpediaDotCom/graphql-kotlin/blob/master/graphql-kotlin-schema-generator/src/test/kotlin/com/expedia/graphql/generator/SchemaGeneratorAsyncTests.kt#L19) or like the following example


```kotlin
class RxJava2Query {
    fun asynchronouslyDo(): Observable<Int> = Observable.just(1)

    fun asynchronouslyDoSingle(): Single<Int> = Single.just(1)

    fun maybe(): Maybe<Int> = Maybe.empty()
}

private class MonadHooks : SchemaGeneratorHooks {
    override fun willResolveMonad(type: KType): KType = when (type.classifier) {
        Observable::class, Single::class, Maybe::class -> type.arguments.firstOrNull()?.type
        else -> type
    } ?: type
}

val configWithRxJavaMonads = getConfig(hooks = MonadHooks())

toSchema(queries = listOf(TopLevelObject(RxJava2Query())), config = configWithRxJavaMonads)
```

This will produce

```graphql
type Query {
  asynchronouslyDo(): Int
  asynchronouslyDoSingle(): Int
  maybe: Int
}
```