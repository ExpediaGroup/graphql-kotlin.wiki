The `toSchema` method requires a [`SchemaGeneratorConfig`](https://github.com/ExpediaDotCom/graphql-kotlin/blob/master/src/main/kotlin/com/expedia/graphql/schema/SchemaGeneratorConfig.kt) object. It has some default settings but you can override them and add custom behaviours for generating your schema.


* `supportedPackages` [Required] - Scope the Kotlin classes that are valid for reflection
* `topLevelQueryName` [Optional] - Set the name of the top level query
* `topLevelMutationName` [Optional] - Set the name of the top level mutation
* `hooks` [Optional] - Set custom behaviours for generating the schema. See [Schema Generator Hooks](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/Schema-Generator-Hooks)
* `monadResolver` [Optional] - Provide custom behaviour for resolving asynchronous objects