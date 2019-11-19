※以下の文書はAmazon Publisher ServicesのドキュメントをAmazonの許諾を得て転載したものです。

# SDK Initialization

## Prerequisites

The APS SDK for Android requires Android 4.4 (KitKat API 19) or later and assumes you have Android Studio or Eclipse installed with Android Development Tools (ADT) Plugin. From SDK version 7.4.2 and onwards, we require Java 8. Familiarity with Android development is also required.

## 1. Add the APS SDK into your project

- Extract and unzip the DTBAndroidSDK file from the downloaded SDK package.
- Add DTBAndroidSDK.aar to your app.
    - File->New->New Module, choose “Import .JAR/.AAR Package” in the pop up dialog
    - In the new dialog box, find DTBAndroidSDK.aar location and import it
    - Go to File->Project Structure->app->Dependencies, add the aar file as dependency

![mmb_ad_import_sdk](https://user-images.githubusercontent.com/1284776/69129603-0e823880-0af2-11ea-8c06-2927640e8a41.png)

- If you are using AdMob, import APSAdMobAdapter.aar into your project by repeating the steps above.
- If you’re using Proguard:
    - First, add the following configuration to your project’s build.gradle file:

```groovy
buildTypes {
  release {
    minifyEnabled true
    proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
  }
}
```

- Second, add the following line to your project’s proguard-rules.pro file:

```
-keep class com.amazon.device.ads.** { *; }
```

## 2. Add permissions/activities to Android Manifest

- Add the following permissions to the Manifest (INTERNET ,  ACCESS_WIFI_STATE and ACCESS_NETWORK_STATE are required)

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```

If you don’t want geo location targeting, please include the following:

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" tools:node="remove"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" tools:node="remove"/>
```

**+Note:** The minSdkVersion supported is 19. If your minSdkVersion is lower than 19, please make changes to your AndroidManifest.xml:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
            xmlns:tools = "http://schemas.android.com/tools"
            package="com.pbs.sampledtbapp"/>
            <uses-sdk tools:overrideLibrary="com.amazon.device.ads"/>
```

## 3. Set your application key

You must set your application key in order to receive ads. This allows APS to track your impressions and clicks, and associate them with your account. You should have your app call the AdRegistration getInstance() method on every app start using the application key:

```java
AdRegistration.getInstance(APP_KEY, getApplicationContext());
```

- Pass MRAID info (required). Choose one depending on your ad server:

```java
// For Google Ad Manager (Google Play Ads Services version 15.0.0 and above)
AdRegistration.setMRAIDSupportedVersions(new String[] {"1.0", "2.0", "3.0"});
AdRegistration.setMRAIDPolicy(MRAIDPolicy.CUSTOM);
```

```java
// For Google Ad Manager (Google Play Ads Services versions below 15.0.0)
AdRegistration.setMRAIDPolicy(MRAIDPolicy.DFP);
```

```java
// For MoPub
AdRegistration.setMRAIDPolicy(MRAIDPolicy.MOPUB);
```

```java
// For other ad servers, pass in the MRAID versions your ad server SDK version support
AdRegistration.setMRAIDSupportedVersions(new String[] {"1.0", "2.0", "3.0"});
AdRegistration.setMRAIDPolicy(MRAIDPolicy.CUSTOM);
```

Please pass in the version number array that your ad server SDK supports.

- For Geo Location Targeting:

```java
AdRegistration.useGeoLocation(true);
```

If your app does not ask for user geo location, the SDK won’t send it even with useGeoLocation() enabled. If you want to send geo location to us, please add location request code in your app.

- To see the logs in detail:

```java
AdRegistration.enableLogging(true);
```

- To enable testing mode:

```java
AdRegistration.enableTesting(true);
```

Do not forget to remove enableTesting() in production as the test ads are not eligible for monetization.
