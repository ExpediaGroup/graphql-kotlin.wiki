`graphql-kotlin` can directly map most Kotlin "primitive" types to standard GraphQL scalar types:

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

## ID

GraphQL supports a the scalar type ID, a unique identifier that is not intended to be human readable. ID's are serialized in the same way as a String but internally can be represented as `String`, `Int`, `Long` or `UUID`. To mark given field as an ID field you have to annotate it with `@GraphQLID` annotation. See [wiki](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/@GraphQLID) for more details.

## Primitive Arrays

graphql-kotlin supports the following primitive array types, by auto-boxing them back their classes, and maps them to a Kotlin list, then does the conversion of the type as normal.

| Kotlin Type           |
|-----------------------|
| `kotlin.IntArray`     |
| `kotlin.LongArray`    |
| `kotlin.ShortArray`   |
| `kotlin.FloatArray`   |
| `kotlin.DoubleArray`  |
| `kotlin.CharArray`    |
| `kotlin.BooleanArray` |



## Custom Scalars

By default, `graphql-kotlin` uses Kotlin reflections to generate all schema objects. If you want to apply custom behavior to the objects, you can also define your own custom scalars. Custom scalars have to be explicitly added to the schema through `SchemaGeneratorHooks.willGenerateGraphQLType`. See more info in the [Generator Configuration Wiki](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/Schema-Generator-Configuration)


Example usage

```kotlin
class CustomSchemaGeneratorHooks : SchemaGeneratorHooks {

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