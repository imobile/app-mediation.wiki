# Integration

## Download the latest Unity plugin

To receive release updates, subscribe to our [GitHub repository](https://github.com/AppLovin/AppLovin-MAX-Unity-Plugin).

[**Unity Plugin 4.3.11 (Android 10.3.4 & iOS 10.3.6)**](https://artifacts.applovin.com/unity/com/applovin/applovin-sdk/AppLovin-MAX-Unity-Plugin-4.3.11-Android-10.3.4-iOS-10.3.6.unitypackage)

## Requirements

Unity 5.x.x+ and [CocoaPods](https://guides.cocoapods.org/using/getting-started.html#getting-started) are required for the plugin to function correctly.

```
Android

AppLovin's SDK, adapters, and the adapters' dependencies will automatically be downloaded and integrated into your exported Android project.
```

```
iOS

When exporting your iOS project, a CocoaPods project with AppLovin's SDK, adapters, and the adapters' dependencies will automatically be generated for you. You must open your project using the generated `.xcworkspace` file and not the `.xcodeproj` file.
```

Please make sure to call all AppLovin MAX APIs on the Unity main thread.

## Integration Manager

**※ AppLovin MAXと共に配信するネットワークについては弊社担当営業よりご提案させていただきます。**

1. メニューバーのAppLovin > Integration Managerを選択します
2. 表示されたダイアログのMediated Networksから配信するネットワークのInstallボタンをクリックします
3. AppLovin Quality ServiceのAppLovin SDK Keyの欄に弊社営業からご連絡したSDK Keyを入力します

## Initialize the SDK

You should start listening to the sdk initialized event before initializing the sdk. Attach an event handler to `OnSdkInitializedEvent` to do so

```cs
MaxSdkCallbacks.OnSdkInitializedEvent += (MaxSdkBase.SdkConfiguration sdkConfiguration) => {
    // AppLovin SDK is initialized, start loading ads
};
```

You should set the SDK key and initialize the MAX SDK as soon as your app launches.

```cs
MaxSdk.SetSdkKey("※SDK keyを入力してください");
MaxSdk.InitializeSdk();
```