Hooks are lifecycle events that are called and triggered while the schema is building that allow users to customize the schema.

For exact names and details of every hook, see the comments and descriptions in our latest [javadocs](https://www.javadoc.io/doc/com.expediagroup/graphql-kotlin-schema-generator) or directly in the source file: [SchemaGeneratorHooks.kt](https://github.com/ExpediaGroup/graphql-kotlin/blob/master/graphql-kotlin-schema-generator/src/main/kotlin/com/expediagroup/graphql/hooks/SchemaGeneratorHooks.kt)


As an example here is how you would write a custom hook and provide it through the configuration


```kotlin
class MyCustomHooks : SchemaGeneratorHooks {
  // Only generate functions that start with "dog"
  // This would probably be better just to use @GraphQLIgnore, but this is just an example
  override fun isValidFunction(function: KFunction<*>) = function.name.startsWith("dog")
}

class Query {
  fun dogSound() = "bark"

  fun catSound() = "meow"
}

val config = SchemaGeneratorConfig(supportedPackages = listOf("org.example"), hooks = MyCustomHooks())

val queries = listOf(TopLevelObject(Query()))

toSchema(queries = queries, config = config)
```

will generate

```graphql

schema {
  query: Query
}

type Query {
  dogSound: String!
}
```

Notice there is no `catSound` function