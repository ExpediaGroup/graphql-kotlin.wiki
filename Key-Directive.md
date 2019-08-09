```graphql
directive @key(fields: _FieldSet!) on OBJECT | INTERFACE
```

The `@key` directive is used to indicate a combination of fields that can be used to uniquely identify and fetch an object or interface. Specified field set can represent single field (e.g. `"id"`), multiple fields (e.g. `"id name"`) or nested selection sets (e.g. `"id user { name }"`).

Key directive should be specified on the root base type as well as all the corresponding federated (i.e. extended) types. Key fields specified in the directive field set should correspond to a valid field on the underlying GraphQL interface/object. Federated extended types should also instrument all the referenced key fields with `@external` directive.

> NOTE: federation spec specifies that multiple @key directives can be applied on the field which is at odds with graphql-spec and currently unsupported by graphql-kotlin.

Example

```kotlin
@KeyDirective(FieldSet("id"))
class Product(val id: String, val name: String)
```

should generate

```graphql
type Product @key(fields: "id") {
  id: String!
  name: String!
}
```