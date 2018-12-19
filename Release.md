- The `pom.xml` should already be `<version>${currentDevVersion}-SNAPSHOT</version>`
- Draft a new release and tag the commit you want to release
  - https://github.com/ExpediaDotCom/graphql-kotlin/releases
  - Travis will automatically build any tags, change the pom to remove `SNAPSHOT`, and push to Maven Central
- Create a PR into master that bumps the version in both the library and example to `<version>${nextDevVersion}-SNAPSHOT</version>`

