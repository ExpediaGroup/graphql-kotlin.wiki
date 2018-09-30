Marker interfaces (i.e. interfaces without any common fields) are exposed as GraphQL union types. All the types that are implementing this marker interface and are available on the classpath will be automatically exposed as objects in the target schema.

```kotlin
```

The above will generate following GraphQL schema

```graphql
```