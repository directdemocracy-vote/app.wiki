# How to create an Android app

## Windows instructions

1. Install [Android Studio](https://developer.android.com/studio)
2. Install [NodeJS](https://nodejs.org)
3. Install [Gradle](https://gradle.org/install/)

Run Android Studio / Tools / SDK Manager / SDK Tools / Shown Package Details and install version 33.0.2

From a PowerShell console install cordova:
```
npm install cordova -g
```

Install the [cordova Android platform](https://cordova.apache.org/docs/en/12.x/guide/platforms/android/index.html).

Create the app:
```
cordova create directdemocracy.app vote.directdemocracy.app DirectDemocracy
cd directdemocracy.app
cordova platform add android
cordova platform add browser
cordova platform ls
cordova requirements
```

Compile the app:
```
cordova build
```

Run the app:
```
cordova run android
```

Use [Chrome Remote Debugger](https://developer.chrome.com/docs/devtools/remote-debugging/) with the emulator to display the Javascript console messages.

To compile for release, you need to create a [keystore](https://developer.android.com/studio/publish/app-signing) named for example `release.jks` and which contains an alias named `release`. Choose the same password for the keystore and the alias. Then, use the following syntax (note the double quotes which are needed on Windows PowerShell):
```powershell
cordova build android --release "--" --keystore=..\android_keystore\release.jks --storePassword=******** --password=******** --alias=release --packageType=apk
```