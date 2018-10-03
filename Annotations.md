`graphql-kotlin` ships with a number of annotation classes to allow you to enhance your GraphQL schema for things that can't be directly derived from Kotlin reflection.

* [@GraphQLContext](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/@GraphQLContext) - Autowire `GraphQLContext` from the environment
* [@GraphQLIgnore](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/@GraphQLIgnore) - Exclude field from the GraphQL schema
* [@GraphQLDescription](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/@GraphQLDescription) - Provide a description for a GraphQL field
* Kotlin built in [@Deprecated](https://github.com/ExpediaDotCom/graphql-kotlin/wiki/@Deprecated) - Apply the GraphQL `@deprecated` directive on the field
