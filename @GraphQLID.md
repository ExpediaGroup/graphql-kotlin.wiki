GraphQL supports a the scalar type `ID`, a unique identifier which is serialized in the same way as a String; however, defining it as an ID signifies that it is not intended to be human‐readable.

`graphql-java` supports mapping to following types to an `ID`:

  * `String`
  * `Int`
  * `Long`
  * `java.util.UUID`

### Example

```kotlin
data class Person(
  @property:GraphQLID
  val id: String,
  val name: String
)

fun createPerson(id: String) = Person(id, "Jane Doe")
```

This would produce the following schema:

```graphql
schema {
  query: TopLevelQuery
}

type TopLevelQuery {
  createPerson(id: ID!): Person!
}

type Person {
  id: ID!
  name: String!
}
```