All Crawljax artifacts use the [Maven Release Plugin](http://maven.apache.org/maven-release/maven-release-plugin/) for making releases.

## Deployment Strategy

Crawljax related artifacts should be deployed to Maven repositories as follows:

1. If all the third-party dependencies of an artifact are already available in Central, then the artifact should be deployed to Central as well via [Sonatype](https://oss.sonatype.org). Make sure to carefully read their [requirements and instructions](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide).
2. Otherwise, it is deployed to [crawljax-mvn-repo](https://github.com/crawljax/crawljax-mvn-repo). Of course we first need to make sure that the missing third-party artifacts are deployed in crawljax-mvn-repo.

This holds for releases as well as snapshots.

### Releases


    mvn release:clean
    mvn release:prepapre
    mvn release:preform

### Snapshots

    mvn clean deploy

