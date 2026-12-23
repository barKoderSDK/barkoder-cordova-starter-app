# Cordova starter app

> **Archived (December 2026):** this 2024 starter is no longer maintained and uses barKoder SDK 1.3. For current sample apps, including Cordova, see [barkoder.com/demo-apps](https://barkoder.com/demo-apps) and [barkoder-cordova-full-demo-app](https://github.com/barKoderSDK/barkoder-cordova-full-demo-app).

This repository contains the starter app for cordova build with the barkoder SDK

## Setup Instructions

Install Cordova Globally

```
npm install -g cordova
```

Create a New Cordova Project

```
cordova create my-cordova-app com.example.cordovaapp CordovaApp
```

Navigate into the Cordova Project

```
cd my-cordova-app
```

Add Android or Ios Platform

```
cordova platform add android
cordova platform add ios
```

Add barkoder-cordova Plugin

```
cordova plugin add barkoder-cordova
```

Clone the repository


Build and Run Your Cordova App

```
cordova build android
cordova run android
```
