GraphQL directives can be used to transform the schema types, fields and arguments as well as modify the runtime behavior of the query (e.g. implement access control, etc). While [GraphQL spec](https://graphql.github.io/graphql-spec/draft/#sec-Type-System.Directives) specifies two types of directives - `executable` (aka query) and `type system` (aka schema) directives, only the latter one is supported by `graphql-kotlin`.

## Default Directives

`@deprecated` - schema directive used to represent deprecated portion of the schema. See [@Deprecated](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/Fields#deprecating-fields) annotation documentation for more details

```graphql
type Query {
  deprecatedQuery: Boolean! @deprecated(reason: "No longer supported")
}
```

`@skip` - query directive that allows for conditional exclusion of fields or fragments

```graphql
query myQuery($shouldSkip: Boolean) {
  myField @skip(if: $shouldSkip)
}
```

`@include` - query directive that allows for conditional inclusion of fields or fragments

```graphql
query myQuery($shouldInclude: Boolean) {
  myField @include(if: $shouldInclude)
}
```

## Custom Directives

Custom directives can be added to the schema using custom annotations:

```kotlin
@GraphQLDirective(
        name = "awesome",
        description = "This element is great",
        locations = [FIELD_DEFINITION]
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
directive @awesome(value: String) on FIELD_DEFINITION

type MyQuery {
   somethingGreat: String @awesome("cool stuff")
}
```

Directives can be added to various places in the schema. See the [graphql.introspection.Introspection.DirectiveLocation](https://github.com/graphql-java/graphql-java/blob/v13.0/src/main/java/graphql/introspection/Introspection.java#L332) enum from `graphql-java` for a full list of valid locations.

**Note that GraphQL directives are currently not available through introspection and you have to use SDL directly instead**. See: [GraphQL issue](https://github.com/facebook/graphql/issues/300) and corresponding [graphql-java issue](https://github.com/graphql-java/graphql-java/issues/1017) for more details. You can easily generate the schema SDL by using convenient extension `print` function on `GraphQLSchema`, e.g.

```kotlin
val mySchema: GraphQLSchema = toSchema(config, queries)
println(mySchema.print())
```

### Naming Convention

As described in the example above, the directive name in the schema will by default come from the `@GraphQLDirective.name` attribute which should follow Lower Camel Case format. If this value is not specified, the directive name will default to the normalized decapitalized name of the annotated annotation (eg: `awesomeDirective` in the example above).

### Customizing Behavior

Directives allow you to customize the behavior of your schema based on some predefined conditions. Common use cases involve limiting functionality based on the user authentication and authorization. You can modify the default behavior of your GraphQLTypes by applying corresponding `SchemaDirectiveWiring` in your custom implementation of `SchemaGeneratorHooks#onRewireGraphQLType`. 

Example of a directive that converts field to lowercase

```kotlin
@GraphQLDirective(name = "lowercase", description = "Modifies the string field to lowercase")
annotation class LowercaseDirective

class LowercaseDirectiveWiring : SchemaDirectiveWiring {

    override fun onField(environment: SchemaDirectiveWiringEnvironment<GraphQLFieldDefinition>): GraphQLFieldDefinition {
        val field = environment.element
        val originalDataFetcher: DataFetcher<Any> = field.dataFetcher

        val lowerCaseFetcher = DataFetcher<String> { dataEnv ->
            originalDataFetcher.get(dataEnv).toString().toLowerCase()
        }
        return field.transform { it.dataFetcher(lowerCaseFetcher) }
    }
}
```

While you can manually apply all the runtime wiring to the corresponding GraphQL types directly in `SchemaGeneratorHooks#onRewireGraphQLType`, we recommend the usage of our [DirectiveWiringHelper](https://github.com/ExpediaDotCom/graphql-kotlin/blob/master/src/main/kotlin/com/expedia/graphql/DirectiveWiringHelper.kt) together with custom [WiringFactory](https://github.com/graphql-java/graphql-java/blob/master/src/main/java/graphql/schema/idl/WiringFactory.java) to simplify integrations. You can also utilize `SchemaDirectiveWiringHelper` with manual `SchemaDirectiveWiring` overrides that will take precedence over the wiring factory. 

```kotlin
class CustomSchemaGeneratorHooks(directiveWiringHelper: DirectiveWiringHelper) : SchemaGeneratorHooks {
 
    override fun onRewireGraphQLType(type: KType, generatedType: GraphQLType): GraphQLType {
        return directiveWiringHelper.onWire(generatedType)
    }
}

val directiveWiringHelper = DirectiveWiringHelper(manualWiring = mapOf("lowercase" to LowercaseDirectiveWiring()))
val schemaGeneratorConfig = SchemaGeneratorConfig(hooks = CustomSchemaGeneratorHooks(directiveWiringHelper))
        
val schema = toSchema(queries = queries, config = schemaGeneratorConfig)
```

While providing directives on different schema elements you will be able to modify the underlying GraphQL types. Keep in mind though that data fetchers are used to resolve the fields so only field directives (and by association their arguments directives) can modify runtime behavior based on the context and user input.

**NOTE: `graphql-kotlin` prioritizes manual wiring overrides over the wirings provided by the `WiringFactory`. This is a different behavior than `graphql-java` which will first attempt to use `WiringFactory` and then fallback to manual overrides.**
 
For more details please refer to the example usage of directives in our [example app](https://github.com/ExpediaDotCom/graphql-kotlin/tree/master/example). 

## Directive Chaining

Directives are applied in the order annotations are declared on the given object. Given

```kotlin
  @Directive1
  @Directive2
  fun doSomething(): String {
    // does something
  }
```

`Directive1` will be applied first followed by the `Directive2`.