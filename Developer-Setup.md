# How to create an Android app

## Windows instructions

1. Install [Android Studio](https://developer.android.com/studio)
2. Install [NodeJS](https://nodejs.org)
3. Install [Gradle](https://gradle.org/install/): check the [compatibility matrix](https://docs.gradle.org/current/userguide/compatibility.html) to see which version of java sdk to install.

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

## How to build the app from this GitHub repository

- Assuming your Windows username is `Olivier`.
- Assuming you checked out this GitHub repository in `C:\msys64\home\Olivier\directdemocracy\app\`.
- Assuming you create a default cordova project in `C:\Users\Olivier\DirectDemocracy`.

In PowerShell, delete the www folder of your cordova projet:
```
cd C:\Users\Olivier\DirectDemocracy
rm www
rm config.xml
mkdir resources
```

In PowerShell with administrator rights, create soft links from the cordova www folder to the app folder:
```
New-Item -Path C:\Users\Olivier\DirectDemocracy\www -ItemType SymbolicLink -Value C:\msys64\home\Olivier\directdemocracy\app\httpdocs\app
New-Item -Path C:\Users\Olivier\DirectDemocracy\config.xml -ItemType SymbolicLink -Value C:\msys64\home\Olivier\directdemocracy\app\cordova\config.xml
New-Item -Path C:\Users\Olivier\DirectDemocracy\resources/android -ItemType SymbolicLink -Value C:\msys64\home\Olivier\directdemocracy\app\cordova\android
```
