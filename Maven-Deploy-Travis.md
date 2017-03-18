# How to deploy to Maven Central (sonatype) using Travis:

It is based on this template:
https://github.com/making/travis-ci-maven-deploy-skelton

http://central.sonatype.org/pages/working-with-pgp-signatures.html

``` console
gpg --gen-key
gpg --list-secret-keys

$ export ENCRYPTION_PASSWORD=<password to encrypt>
$ openssl aes-256-cbc -pass pass:$ENCRYPTION_PASSWORD -in ~/.gnupg/secring.gpg -out deploy/secring.gpg.enc
$ openssl aes-256-cbc -pass pass:$ENCRYPTION_PASSWORD -in ~/.gnupg/pubring.gpg -out deploy/pubring.gpg.enc

travis env set SONATYPE_USERNAME <uid>
travis env set SONATYPE_PASSWORD <pwd1>
travis env set ENCRYPTION_PASSWORD <pwd2>
travis env set GPG_KEYNAME <the key looks like:B56B4CE4
travis env set GPG_PASSPHRASE <passphase>
```