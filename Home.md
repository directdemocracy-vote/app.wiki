# How to create an Android app

## Windows instructions

1. Install [Android Studio](https://developer.android.com/studio)
2. Install [NodeJS](https://nodejs.org)
3. (Install [NVM](https://github.com/coreybutler/nvm-windows/releases))
4. Install [Gradle](https://gradle.org/install/)

Run Android Studio / Tools / SDK Manager / SDK Tools / Shown Package Details and install version 33.0.2

From a PowerShell console:
```
npm install framework7-cli -g
npm install cordova -g
mkdir directdemocracy.app
cd directdemocracy.app
framework7 create --ui
npm install
npm start
npm run build-cordova
```
