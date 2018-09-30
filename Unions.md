Marker interfaces (i.e. interfaces without any common fields) are exposed as GraphQL union types. All the types that are implementing this marker interface and are available on the classpath will be automatically exposed as objects in the target schema.

```kotlin
interface BodyPart

enum class BodyType {
    HAND,
    LEG
}

class Hand: BodyPart {
    fun write(): String = "writing"
}

class Leg: BodyPart {
    fun walk(): String = "walking"
}

class PolymorphicQuery {
    fun bodyPart(type: BodyType): BodyPart? = when(type) {
        BodyType.HAND -> Hand()
        BodyType.LEG -> Leg()
        else -> null
    }
}
```

The above will generate following GraphQL schema

```graphql
union BodyPart = Hand | Leg

enum BodyType {
  HAND
  LEG
}

type Hand {
  write: String!
}

type Leg {
  walk: String!
}

type TopLevelQuery {
  bodyPart(type: BodyType!): BodyPart
}
```