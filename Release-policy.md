All Crawljax artifacts use the [Maven Release Plugin](http://maven.apache.org/maven-release/maven-release-plugin/) for making releases.

## Deployment Strategy

Crawljax related artifacts should be deployed to Maven repositories as follows:

1. If all the third-party dependencies of an artifact are already available in Central, then the artifact should be deployed to Central as well via [Sonatype](https://oss.sonatype.org). Make sure to carefully read their [requirements and instructions](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide).
2. Otherwise, it is deployed to [crawljax-mvn-repo](https://github.com/crawljax/crawljax-mvn-repo). Of course we first need to make sure that the missing third-party artifacts are deployed in crawljax-mvn-repo.

This holds for releases as well as snapshots.

## Releasing Parent POMs

The hierarchy of the poms in Crawljax is as follows:

* Crawljax [parent-pom](https://github.com/crawljax/parent-pom) inherits from sonatype [oss-parent](http://repo1.maven.org/maven2/org/sonatype/oss/oss-parent/)
* [crawljax](https://github.com/crawljax/crawljax) and [plugins-parent-pom](https://github.com/crawljax/plugins-parent-pom) inherit from crawljax [parent-pom](https://github.com/crawljax/parent-pom)
* All plugin poms inherit from [plugins-parent-pom](https://github.com/crawljax/plugins-parent-pom)

The ``version`` of [parent-pom](https://github.com/crawljax/parent-pom) reflects the version of the last Crawljax release. Therefore, before releasing Crawljax, the parent-pom should be released first.

## Maven Release Commands

### Releases


    mvn release:clean
    mvn release:prepapre
    mvn release:perform

When releasing to Central, make sure to promote (close/release) the artifact on [oss.sonatype.org](https://oss.sonatype.org) after a successful ``release:perform``.

### Snapshots

    mvn clean deploy

## Updating the website

Once a release is made, the following items need to be updated:

### JavaDoc APIs

The [latest release API](http://crawljax.com/apidocs/) need to be updated with ``target/checkout/target/apidocs``

### Crawljax Zip

The [downloads page](http://crawljax.com/downloads/) needs to be updated with the new zip file that contains the crawljax release (jar, source, javadoc) and all of the dependencies.