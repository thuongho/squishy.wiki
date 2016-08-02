# Getting GCM to play nice with Ionic App
## Create a new project
1. Go to [Google Developers Console](https://cloud.google.com/console)
2. Create an empty project
3. **Project name:** PartySquasher
4. Create

Copy down GCM info
* **Project ID**: partysquasher
* **Project number**: 39321230002

## Enabling the GCM service
1. Go to Use Google APIs
2. Click Enable and manage APIs
3. Click on + ENABLE API
4. Search Google Cloud Messaging
5. Click ENABLE

**Note**: _Click **Go to Credentials** for next section_

## API Key
1. Navigate to Credentials or if clicked on Go to Credentials from above
2. **Name**: PartySquasherKey
3. **SHA1**: run `keytool -list -v -keystore ~/.android/debug.keystore` (keystore obtained through step below)
4. Create Api Key

### Create Keystore with Android Studio
* Install Android Studio
* Load the android folder into Android Studio
* Tools > android... > SDK Manager > Android SDK  to get the missing compatible SDK.
* File > Project Structure... > Compile and Build Tool
* Plug device in and switch device to [USB debugging](https://github.com/thuongho/squishy/wiki/Android-Testing)
* Run the build so that Keystore is created in ~/.android/debug.keystore

### Info
The SDK tool invoke Keytool to automatically create a debug keystore and key. This debug key is then used to automatically sign the APK, so you do not need to sign the package with your own key. **You cannot release your application to the public when signed with the debug certificate.**

    Keystore name: "debug.keystore"
    Keystore password: "android"
    Key alias: "androiddebugkey"
    Key password: "android"
    CN: "CN=Android Debug,O=Android,C=US"

## Hooking up Ionic.io
1. run `ionic config set gcm_key <your-gcm-project-number>`
2. Go to Ionic.io
3. PartySquasher app > Settings > Certificates > partysquasher > edit > android
4. Paste GCM API Key

## Reinstall the cordova push plugin
1. run `ionic plugin list`
2. run `ionic plugin rm phonegap-plugin-push`
3. run `n file
4. run `ionic plugin add phonegap-plugin-push --variable SENDER_ID="39321230002"`
5. run `ionic config set dev_push false`
6. run `ionic build android`

### Links
* [Ionic Android Push Profiles](http://docs.ionic.io/docs/android-push-profiles)
* [Sign Your App](https://developer.android.com/studio/publish/app-signing.html#cert) (production)