## Installation

Using a JVM dependency manager, simply link `graphql-kotlin` to your project.

With Maven:

```xml
<dependency>
  <groupId>com.expedia.www</groupId>
  <artifactId>graphql-kotlin</artifactId>
  <version>${latestVersion}</version>
</dependency>
```

With Gradle:

```groovy
compile(group: 'com.expedia.www', name: 'graphql-kotlin', version: "$latestVersion")
```

You can see the lastest version in [Maven Central](https://search.maven.org/artifact/com.expedia.www/graphql-kotlin)

## Generating a schema

`graphql-kotlin` provides a single function, `toSchema`, to generate a schema from Kotlin objects.

```kotlin
class Query {
  fun getNumber() = 1
}

val queries = listOf(TopLevelObjectDef(Query()))
val config = SchemaGeneratorConfig(listOf("com.expedia"))
val schema: GraphQLSchema = toSchema(queries, config)
```

generates a `GraphQLSchema` with IDL that looks like this:

```graphql
schema {
  query: TopLevelQuery
}

type TopLevelQuery {
  getNumber: Int!
}
```

The `GraphQLSchema` generated can be used to expose a GraphQL API endpoint.

### `toSchema`

This function accepts three arguments: `queries`, `mutations`, and `config`. The `queries` and `mutations` are a list of `TopLevelObjectDef`. See below on why we use this wrapper class. The `config` contains all the extra information you need to pass, including custom hooks, supported packages, and name overrides. See the full documentation [in the wiki](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/Schema-Generator-Configuration)

You can see the function definition [in the source](https://github.com/ExpediaDotCom/graphql-kotlin/blob/master/src/main/kotlin/com/expedia/graphql/toSchema.kt)

### Class `TopLevelObjectDef`

`toSchema` uses Kotlin reflection to build a GraphQL schema from given classes using `graphql-java`'s schema builder. We don't just pass a `KClass` though, we have to actually pass an object, because the functions on the object are transformed into the query or mutation's data fetchers. In most cases, a `TopLevelObjectDef` can be constructed with just an object:

```kotlin
class Query {
  fun getNumber() = 1
}

val def = TopLevelObjectDef(query)

toSchema(listOf(def))
```

In the above case, `toSchema` will use `query::class` as the reflection target, and `query` as the data fetcher target.

In a lot of cases, such as with Spring AOP, the object (or bean) being used to generate a schema is a dynamic proxy. In this case, `query::class` is not `Query`, but rather a generated class that will confuse the schema generator. To specify the `KClass` to use for reflection on a proxy, pass the class to `TopLevelObjectDef`:

```kotlin
@Component
class Query {
  @Timed
  fun getNumber() = 1
}

val query = getObjectFromBean()
val customDef = TopLevelObjectDef(query, Query::class)

toSchema(listOf(customDef))
``` 