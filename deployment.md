# General Requirements

Artifacts are deployed to Maven Central where possible. We have automated this process as much as possible, but a few steps must be followed.

1. Make sure you are a developer registered with Sonatype for the `edu.cornell.ncrn` groupId. This can be accomplished on the Sonatype issue tracker, with the original issue listing the [developers](https://issues.sonatype.org/browse/OSSRH-41156?focusedCommentId=493857&page=com.atlassian.jira.plugin.system.issuetabpanels%3Acomment-tabpanel#comment-493857) at the time of initial release.
2. Follow the instructions for [creating PGP keys](https://central.sonatype.org/pages/working-with-pgp-signatures.html) (typically using GPG) and creating a [settings.xml](https://central.sonatype.org/pages/apache-maven.html). On Brandon's system, `settings.xml` is a link to `sonatype.xml`: `/home/brandon/.m2/settings.xml -> /home/brandon/.m2/sonatype.xml`; some software expects other filenames, but the same content.

# Maven Instructions

For repositories using the maven build system, you should be able to just run `mvn clean deploy` from the root directory of the repository. This will prompt you for your PGP passphrase, and stage the artifacts for automated release. If something goes wrong, you may want to check out a sontatype [video starting here](https://youtu.be/dXR4pJ_zS-0?t=3m59s) for assistance with debugging, and follow up on the Sonatype issue tracker if necessary.

If all else fails, the [top-level overview](https://maven.apache.org/repository/guide-central-repository-upload.html) of the publishing process may be a good resource.

##  Known repositories

### v3

* [ced2ar-rdb](https://github.com/ncrncornell/ced2ar-rdb) publishes `ced2ar3-rdb` and `ced2ar3-rdb-tests`.

### v2

### other

