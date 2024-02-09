## Build
- The project uses JAVA with **JDK version 17** (see `.github/workflows/build.yml` and `.jitpack.yml`)

## Publish a new release
The publishing process is largely automated via the [`publish.gradle`](https://github.com/eltos/SimpleDialogFragments/blob/main/publish.gradle) and [`simpledialogfragments/publish.gradle`](https://github.com/eltos/SimpleDialogFragments/blob/main/simpledialogfragments/publish.gradle) files, thanks to the excellent tutorial [Publishing Android libraries to MavenCentral in 2021](https://getstream.io/blog/publishing-libraries-to-mavencentral-2021).
- Create or update the project root `local.properties` file to supply the required credentials
  ```properties
  # GPG signing key (mandatory for maven central)
  # secretKeyRingFile must be in binary format, e.g. gpg --export-secret-keys XXXX > XXXX.gpg
  signing.keyId=XXXX
  signing.password=XXXX
  signing.secretKeyRingFile=PATH\\TO\\XXXX.gpg
  # Sonatype credentials
  # https://s01.oss.sonatype.org
  ossrhUsername=XXXX
  ossrhPassword=XXXX
  sonatypeStagingProfileId=XXXX
  ```
- Increment the version in project root [`build.gradle`](https://github.com/eltos/SimpleDialogFragments/blob/main/build.gradle) file
  ```gradle
  // Version number used for simpledialogfragments library, testApp and maven repository
  ext {
    VERSION = '0.0'
    VERSION_NR = 000
  }
  ```
- Select and run the [***Release new version***](https://github.com/eltos/SimpleDialogFragments/blob/main/.idea/runConfigurations/Release_new_version.xml) run configuration in Android Studio or call it with `.\gradlew release`  
  It will build and upload the release, update the README, make a git commit and tag the new version  
  ![run](https://user-images.githubusercontent.com/19860638/169651499-c8c56811-ff08-4d44-862f-831583eea161.png)
- Publish the release at https://s01.oss.sonatype.org/#stagingRepositories
- Push to GitHub and create release notes at https://github.com/eltos/SimpleDialogFragments/releases
