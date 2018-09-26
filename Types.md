For the most part, `graphql-kotlin` can directly map most Kotlin "primitive" types to standard GraphQL scalar types:

## Scalars

| Kotlin Type         | GraphQL Type |
|---------------------|--------------|
| `kotlin.Int`        | `Int`        |
| `kotlin.Long`       | `Long`       |
| `kotlin.Short`      | `Short`      |
| `kotlin.Float`      | `Float`      |
| `kotlin.Double`     | `Float`      |
| `kotlin.BigInteger` | `BigInteger` |
| `kotlin.BigDecimal` | `BigDecimal` |
| `kotlin.Char`       | `Char`       |
| `kotlin.String`     | `String`     |
| `kotlin.Boolean`    | `Boolean`    |

`graphql-kotlin` also ships with a few extension scalar types:

## Custom Scalars

By default, `graphql-kotlin` uses Kotlin reflections to generate all schema objects. If you want to apply custom behavior to the objects, you can define custom scalars and expose it to your schema using `com.expedia.graphql.schema.hooks.SchemaGeneratorHooks`. Example usage

```kotlin
class CustomSchemaGeneratorHooks: NoopSchemaGeneratorHooks() {

  override fun willGenerateGraphQLType(type: KType): GraphQLType? = when (type.classifier as? KClass<*>) {
    UUID::class -> graphqlUUIDType
    else -> null
  }
}

val graphqlUUIDType = GraphQLScalarType("UUID",
    "A type representing a formatted java.util.UUID",
    object: Coercing<UUID, String> { ... }
)
```

Once the scalars are registered you can use them anywhere in the schema as regular objects.

## List Types

Both `kotlin.Array` and `kotlin.collections.List` are automatically mapped to the GraphQL `List` type. Type arguments provided to Kotlin collections are used as the type arguments in the GraphQL `List` type. 

```kotlin
class SimpleQuery {
  fun generateList(): List<Int> {
    val random = Random()
    return (1..10).map { random.nextInt(100) }.toList()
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

## Nullability

Both GraphQL and Kotlin have nullable as a marked typed so we can generated null safe schemas.

```kotlin
class SimpleQuery {
  fun generateNullableNumber(): Int? {
    val num = Random().nextInt(100)
    return if (num < 50) num else null
  }

  fun generateNumber(): Int = Random().nextInt(100)
}
```

The above Kotlin code would produce the following GraphQL schema:

```graphql
schema {
  query: TopLevelQuery
}

type TopLevelQuery {
  generateNullableNumber: Int

  generateNumber: Int!
}
```