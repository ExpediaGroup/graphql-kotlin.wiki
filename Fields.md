Any public fields on the returned objects will be exposed as part of the schema unless they are explicitly marked to be ignored with `@GraphQLIgnore` annotation. Documentation and deprecation information is also supported. For more details about different annotations see sections below.

```kotlin
@GraphQLDescription("A useful widget")
data class Widget(
    @property:GraphQLDescription("The widget's value that can be null")
    val value: Int?,
    @property:Deprecated(message = "This field is deprecated", replaceWith = ReplaceWith("value"))
    @property:GraphQLDescription("The widget's deprecated value that shouldn't be used")
    val deprecatedValue: Int? = value,
    @property:GraphQLIgnore
    val ignoredField: String? = "ignored",
    private val hiddenField: String? = "hidden"
)
```

The above Kotlin code would produce the following GraphQL object type:

```graphql
"""A useful widget"""
type Widget {
  """DEPRECATED: The widget's deprecated value that shouldn't be used"""
  deprecatedValue: Int @deprecated(reason: "This field is deprecated, replace with value")

  """The widget's value that can be null"""
  value: Int
```