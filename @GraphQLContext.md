All GraphQL servers have a concept of a "context". A GraphQL context contains metadata that is useful to the GraphQL server, but shouldn't necessarily be part of the GraphQL query's API. A prime example of something that is appropriate for the GraphQL context would be trace headers for an OpenTracing system such as [Haystack](https://expediadotcom.github.io/haystack). The GraphQL query itself does not need the information to perform its function, but the server itself needs the information to ensure observability.

The contents of the GraphQL context vary across GraphQL applications. For JVM based applications, `graphql-java-servlet` provides a simple mechanism to build context per query execution. See [graphql-java-servlet](https://github.com/graphql-java-kickstart/graphql-java-servlet) documentation for more details.

Once your application is configured to build your custom `MyGraphQLContext`, simply add `@GraphQLContext` annotation to any function argument and the corresponding GraphQL context from the environment will be automatically injected during execution.

```kotlin
class ContextualQuery {

    fun contextualQuery(
        value: Int,
        @GraphQLContext context: MyGraphQLContext
    ): ContextualResponse = ContextualResponse(value, context.myCustomValue)
}
```

The above query would produce the following GraphQL schema:

```graphql
schema {
  query: TopLevelQuery
}

type TopLevelQuery {
  contextualQuery(
    value: Int!
  ): ContextualResponse!
}
```

Note that the `@GraphQLContext` annotated argument is not reflected in the GraphQL schema.