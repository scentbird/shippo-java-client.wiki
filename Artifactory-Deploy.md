How to deploy to Artifactory?

```bash
mvn deploy \
-DskipTests \
-Dmaven.javadoc.skip=true \
-DartifactoryContextUrl=<artifactory_context_url> \
-DartifactoryUsername=<username_here> \
-DartifactoryPassword=<password_here> \
-DartifactoryReleaseRepoKey=<stable_repo_key>
```
