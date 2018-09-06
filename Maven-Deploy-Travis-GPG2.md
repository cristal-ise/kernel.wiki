## Guide to deploy to Maven Central (sonatype) using Travis
_This guide requires .travis.yml and .maven.xml files on the projects root directory._

### Steps to follow
1. Create a JIRA Account at sonatype.org and create a new OOSRH ticket
  
    These steps are explained in this guide: http://central.sonatype.org/pages/ossrh-guide.html.
    In the ticket explain that you want to be able to administrate the existing `org.cristalise` groupdId.

1. Generate Pretty Good Privacy (PGP) keys

    These steps are explained in this guide: http://central.sonatype.org/pages/working-with-pgp-signatures.html.
    Use `gpg --list-secret-keys` to find the keyid or keyname. In the guide such keyid is `C6EED57A` and this 
    is what you need to find in your gpg database, and use for `GPG_KEYNAME` environment variable bellow.
    
    *Note: GPG2 version uses keybox (.kbx) file which contains both public and secret keys.*

1. Distribute your public key

    `gpg --keyserver hkp://pool.sks-keyservers.net --send-keys <keyid>`

1. Install Travis Client

    [Ruby](https://www.ruby-lang.org/en/downloads/) installed on your system is required to use the Travis client.
    Guide and packages are available here https://rubygems.org/pages/download.

    `gem install travis` to install the client.

    `travis version` to check if the client is correctly installed.

1. Modify travis file (`.travis.yml`) content.

    *Project version: This will set the project version from the `pom.xml` to an environment variable 
     `project.version`*

       `before_deploy:`
       `- mvn help:evaluate -N -Dexpression=project.version|grep -v '\['`
       `- export project_version=$(mvn help:evaluate -N -Dexpression=project.version|grep -v '\[')`

    *Deploy part: Execute `travis setup releases` on the project's root directory. You will be asked for your GitHub 
     username and password.  This will create the deploy part in `.yml` file.  For details about api_key see 
     https://docs.travis-ci.com/user/deployment/releases/*

       `deploy:`
          `provider: releases`
          `api_key:`
             `secure: **** (some long encrypted key)`
          `file:`
             `- <project>/target/<name>-$project_version.jar`
          `skip_cleanup: true`
          `on:`
             `repo: *** repository`
          `name: $project_version`