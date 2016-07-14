To upload a new version of the SDK to [Bintray and JCenter](https://bintray.com/telenordigital/maven/connect-android-sdk) do the following:

1. Build the project so that the aar artefacts and javadoc are up to date.
1. If you haven't already done so make a new release on Github beforehand.
1. From the command line run
```bash
./gradlew bintrayUpload -PbintrayUser=<username> -PbintrayKey=<username_api_key> -PdryRun=false
```
Where the `<username>` is a Bintray user with proper access rights to the telenordigital organisation and connect-android-sdk package on Bintray. The `<username_api_key>` is the API Key found under https://bintray.com/profile/edit.