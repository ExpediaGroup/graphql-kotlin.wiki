Custom directives can be added to the schema using custom annotations:

```kotlin
@GraphQLDirective(
        name = "Awesome",
        description = "This element is great",
        locations = [FIELD, FIELD_DEFINITION]
)
annotation class AwesomeDirective(val value: String)

class MyQuery {
    @AwesomeDirective("cool stuff")
    val somethingGreat: String = "Hello World"
}
```

The directive will then added to the schema as:

```graphql
# This element is great
directive @awesome(value: String) on FIELD | FIELD_DEFINITION

# Directives: awesome 
type MyQuery {
   somethingGreat: String @awesome("cool stuff")
}
```

Directives can be added to various places in the schema, to see the full list see the [graphql.introspection.Introspection.DirectiveLocation enum](https://github.com/graphql-java/graphql-java/blob/master/src/main/java/graphql/introspection/Introspection.java#L296) from `graphql-java`.

**Note that GraphQL directives are currently not available through introspection**. See: [GraphQL issue](https://github.com/facebook/graphql/issues/300) and corresponding [graphql-java issue](https://github.com/graphql-java/graphql-java/issues/1017) for more details.

## Naming Convention

As described in the example above, the directive name in the schema will by default come from the `@GraphQLDirective.name` attribute.
If this value is not specified like an empty string, the directive name will be the name of the annotated annotation (eg: `AwesomeDirective`). 

For more readibility, the name used by the schema will be decapitalized so `Awesome` becomes `awesome` and `AwesomeDirective` would be `awesomeDirective`.