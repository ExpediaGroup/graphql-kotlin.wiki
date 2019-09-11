Both `kotlin.Array` and `kotlin.collections.List` are automatically mapped to the GraphQL `List` type (For unsupported use cases see below). Type arguments provided to Kotlin collections are used as the type arguments in the GraphQL `List` type. Kotlin specialized classes representing arrays of Java primitive types without boxing overhead (e.g. `IntArray`) are also supported.

```kotlin
class SimpleQuery {
  fun generateList(): List<Int> {
    // some logic here that generates list
  }

  fun doSomethingWithIntArray(ints: IntArray): String {
    // some logic here that processes array
  }
```

The above Kotlin class would produce the following GraphQL schema:

```graphql
schema {
  query: Query
}

type Query {
  generateList: [Int!]!
  doSomethingWithIntArray(ints: [Int!]!): String!
}
```

### Primitive Arrays

`graphql-kotlin-schema-generator` supports the following primitive array types without autoboxing overhead. Similarly to the  `kotlin.Array` of objects the underlying type is automatically mapped to GraphQL `List` type.

| Kotlin Type           |
|-----------------------|
| `kotlin.IntArray`     |
| `kotlin.LongArray`    |
| `kotlin.ShortArray`   |
| `kotlin.FloatArray`   |
| `kotlin.DoubleArray`  |
| `kotlin.CharArray`    |
| `kotlin.BooleanArray` |

### Unsupported Types
Since the GraphQL spec only supports `Lists` that do not have the same behaviour restrictions other Collections in Java/Kotlin, we only support explicitly `Lists` and primitive arrays. That means the other following types are not support even though they are "Collections"

* `List` for input
  * Since we cannot have interfaces as arguments in GraphQL you must use a supported Kotlin Class for input types
* `Set` https://github.com/ExpediaDotCom/graphql-kotlin/issues/201
* `Map`
* `LinkedList`
* `Tree`