`graphql-kotlin-schema-generator` ships with a number of annotation classes to allow you to enhance your GraphQL schema for things that can't be directly derived from Kotlin reflection.

* [@GraphQLContext](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/@GraphQLContext) - Autowire `GraphQLContext` from the environment
* [@GraphQLDescription](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/Fields#documenting-fields) - Provide a description for a GraphQL field
* [@GraphQLDirective](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/Schema-Directives) - Registers directive on a GraphQL field
* [@GraphQLID](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/Scalars#id) - Marks given field as GraphQL `ID`
* [@GraphQLIgnore](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/Fields#excluding-fields-from-schema) - Exclude field from the GraphQL schema
* [@GraphQLName](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/Fields#documenting-fields) - Override the name used for the type
* Kotlin built in [@Deprecated](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/Fields#deprecating-fields) - Apply the GraphQL `@deprecated` directive on the field
