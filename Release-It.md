##Prepare the release:

- update changelog
- Change all version numbers in pom files (remove `-SNAPSHOT`)
- run `mvn clean install`
- commit changes in pom and generated AndroidManifest.xml files.

##Do the deploy:

```
mvn source:jar javadoc:jar -P sign deploy
```
(you will be prompted for your gpg key passphrase)

After all artifacts has been uploaded, you have to approve the relase in nexus repository manager:

- sign into nexus: https://oss.sonatype.org/

##Prepare the next release

- Change all version numbers in pom files ( version number++  plus `-SNAPSHOT`)
- run `mvn clean install`
- commit changes in pom files and generated AndroidManifest.xml files.

##Update Documentation

- `git clone https://github.com/selendroid/selendroid.io.git`
- update version number in file: https://github.com/selendroid/selendroid.io/blob/master/_config/site.yml
- release the documentation as described [here](https://github.com/selendroid/selendroid/wiki/Releasing-Documentation)