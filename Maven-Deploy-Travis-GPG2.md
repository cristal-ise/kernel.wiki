## Guide to deploy to Maven Central (sonatype) using Travis
_This guide requires .travis.yml and .maven.xml files on the projects root directory._

### Steps to follow
1. Create a JIRA Account at sonatype.org and create a new OOSRH ticket
  
    These steps are explained in this guide: http://central.sonatype.org/pages/ossrh-guide.html.
    In the ticket explain that you want to be able to administrate the existing `org.cristalise` groupdId.

1. Install Travis Client

    [Ruby](https://www.ruby-lang.org/en/downloads/) installed on your system is required to use the Travis client.
    Guide and packages are available here https://rubygems.org/pages/download.

    `gem install travis` this will create entries on your .travis.yml.

    `travis version` to check if the client is correctly installed.

1. Generate Pretty Good Privacy (PGP) keys

    These steps are explained in this guide: http://central.sonatype.org/pages/working-with-pgp-signatures.html.
    Use `gpg --list-secret-keys` to find the keyid or keyname. In the guide such keyid is `C6EED57A` and this 
    is what you need to find in your gpg database, and use for `GPG_KEYNAME` environment variable bellow.
    
    *Note: GPG2 version uses keybox (.kbx) file which contains both public and secret keys.*

1. Distribute your public key

    `gpg --keyserver hkp://pool.sks-keyservers.net --send-keys <keyid>`