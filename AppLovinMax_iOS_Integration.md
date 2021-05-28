# Integration

## Download the latest SDK

**※ CocoaPodsを利用せずに手動でSDKを導入したい場合は弊社営業にご連絡ください。**

### CocoaPods (Recommended)

Add the following line to your Podfile.

**※ AppLovin MAXと共に配信するネットワークについては弊社担当営業よりご提案させていただきます。**

```
# Sources
source 'https://github.com/CocoaPods/Specs.git'

# Settings
use_frameworks!
inhibit_all_warnings!
# Pods
target 'YOUR_PROJECT_NAME' do
    pod 'AppLovinSDK'
    pod 'AppLovinMediationByteDanceAdapter'          # Pangleを利用しない場合は削除
    pod 'AppLovinMediationGoogleAdapter'             # AdMobを利用しない場合は削除
    pod 'AppLovinMediationGoogleAdManagerAdapter'    # Ad Managerを利用しない場合は削除
    pod 'AppLovinMediationMaioAdapter'               # maioを利用しない場合は削除
    pod 'AppLovinMediationNendAdapter'               # nendを利用しない場合は削除
    pod 'AppLovinMediationUnityAdsAdapter'           # Unity Adsを利用しない場合は削除
    pod 'AppLovinMediationIronSourceAdapter'         # ironSourceを利用しない場合は削除
end
```

Run the following on the command line.

```
pod install --repo-update
```

To receive release updates, subscribe to our [GitHub repository](https://github.com/AppLovin/AppLovin-MAX-SDK-iOS) .

Note: AppLovin SDK requires the minimum iOS deployment target to be iOS 9.0 and above.

### Add your Google AdMob App ID

**※ AdMobをご利用の場合は以下の設定を追加してください。**

In your app's `Info.plist` , add a `GADApplicationIdentifier` key with a string value of your AdMob App ID.

```xml
<key>GADApplicationIdentifier</key>
<string>YOUR_ADMOB_APP_ID</string>
```

### Enable Google Ad Manager

**※ Ad Managerをご利用の場合は以下の設定を追加してください。**

In your app's `Info.plist` , add a `GADIsAdManagerApp` with the value of YES.

```xml
<key>GADIsAdManagerApp</key>
<string>YES</string>
```

### Disable App Transport Security

**※ AdMob、Ad Manager、Pangle、ironSourceをご利用の場合は以下の設定を追加してください。**

Disable App Transport Security (ATS) by adding `NSAppTransportSecurity` to your app's `Info.plist` . Then add the key `NSAllowsArbitraryLoads` and set to `YES` . Make sure this is the ONLY key present.

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```

## Add your AppLovin SDK Key

Go to your Project Settings. Select Info, click on one of the rows of Custom iOS Properties and click the + to add a new row. The key of the new row key should be `AppLovinSdkKey` and it should have your SDK key value.

**※ SDK keyにつきましては弊社営業からご連絡いたします。**

## Initialize the SDK

Add the snippet below into your app delegate’s `application:applicationDidFinishLaunching:` method:

```objc
// Objective-C

#import <AppLovinSDK/AppLovinSDK.h>
...

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [ALSdk shared].mediationProvider = @"max";
    [[ALSdk shared] initializeSdkWithCompletionHandler:^(ALSdkConfiguration *configuration) {
        // AppLovin SDK is initialized, start loading ads
    }];

    ...
```

```swift
// Swift

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate
{
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool
    {
        ALSdk.shared()!.mediationProvider = "max"
        ALSdk.shared()!.initializeSdk { (configuration: ALSdkConfiguration) in
            // AppLovin SDK is initialized, start loading ads
        }

        ...
```

## SKAdNetwork

SKAdNetwork is a privacy safe method provided by Apple for ad networks to track installs. Up until iOS 14, most ad network campaign attribution has been based on a user’s IDFA, but on iOS 14 and beyond, SKAdNetwork will be used by advertisers to measure campaigns by attributing installs without an advertising ID. SKAdNetwork IDs for mediated networks will be provided in the Preparing Mediated Networks page.

To use SKAdNetwork, app developers must define which networks have permission to show ads within their app. Please add the SKAdNetworkIdentifiers listed below to your app's Info.plist file as described [here](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_the_participating_apps) .

Please use the following for AppLovin SKAdNetwork IDs:

```xml
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>2U9PT9HC89.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>4468km3ulz.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>4FZDC2EVR5.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>7UG5ZH24HU.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>8s468mfl3y.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>9RD848Q2BZ.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>9T245VHMPL.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>av6w8kgt66.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>F38H382JLK.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>hs6bdukanm.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>KBD757YWX3.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>ludvb6z3bs.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>M8DBW4SV7C.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>mlmmfzh3r3.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>prcb7njmu6.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>t38b2kh725.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>TL55SBB4FM.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>WZMMZ9FP6W.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>YCLNXRL5PM.skadnetwork</string>
</dict>
<dict>
    <key>SKAdNetworkIdentifier</key>
    <string>ydx93a7ass.skadnetwork</string>
</dict>
```