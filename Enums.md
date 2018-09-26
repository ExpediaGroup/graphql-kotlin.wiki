Enums are automatically mapped to GraphQL enum type.

```kotlin
enum class MyEnumType {
  ONE,
  TWO
}
```

Above enum will be generated as following GraphQL object

```graphql
enum MyEnumType {
  ONE
  TWO
}

```