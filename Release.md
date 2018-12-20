1. The `pom.xml` should already be `<version>${currentDevVersion}-SNAPSHOT</version>`

2. Draft a new release and tag the commit (usually just `master`) you want to release as `${currentDevVersion}` https://github.com/ExpediaDotCom/graphql-kotlin/releases
    - When drafting a new release, look at the commit history and comment any new features that were made
    - Travis will automatically build any tags, change the pom to remove `SNAPSHOT`, and push to Maven Central

3. Create a PR into master that bumps the version in both the library and example to `<version>${nextDevVersion}-SNAPSHOT</version>`

