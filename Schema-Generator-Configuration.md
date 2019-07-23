The `toSchema` method requires a [`SchemaGeneratorConfig`](https://github.com/ExpediaDotCom/graphql-kotlin/blob/master/graphql-kotlin-schema-generator/src/main/kotlin/com/expedia/graphql/SchemaGeneratorConfig.kt) object. It has some default settings but you can override them and add custom behaviours for generating your schema.


* `supportedPackages` [Required] - Scope the Kotlin classes that are valid for reflection
* `topLevelNames` [Optional] - Set the name of the top level fields
* `hooks` [Optional] - Set custom behaviours for generating the schema. See [Schema Generator Hooks](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/Schema-Generator-Hooks)
* `dataFetcherFactory` [Optional] - Sets custom behavior for data fetchers