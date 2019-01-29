1. The `pom.xml` should already be `${currentVersion}-SNAPSHOT`

2. Draft a new release and tag the commit (usually just `master`) you want to release as `${currentVersion}` https://github.com/ExpediaDotCom/graphql-kotlin/releases
    - When drafting a new release, look at the commit history and comment any new features that were made
    - Travis will automatically build any tags, change the pom to remove `-SNAPSHOT`, and push to Maven Central
    - Travis will create a new branch that bumps the version in both the library and example to `${nextVersion}-SNAPSHOT`

3. Create a new PR for the Travis branch for the snapshot updates

