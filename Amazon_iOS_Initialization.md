# SDK Initialization

※以下の文書はAmazon Publisher Servicesのドキュメントを、Amazonの許諾を得て転載したものです。

## Import APS SDK

The APS mobile API for iOS requires iOS 9.0 or later and currently supports display banners, interstitials, and video ads.

In XCode:

1. Open your app in Xcode.
2. Drag and drop DTBiOSSDK.framework and “embed and sign” the SDK into your project.
3. If you are using AdMob, be sure to download the APS AdMob SDK and import the APSAdMobAdapter.framework into your project.
4. Add the following frameworks if they are not already linked:
    - AdSupport
    - CoreGraphics
    - CoreTelephony
    - SystemConfiguration
    - CoreLocation(include only when you plan to send us geo location info)

## Handling APS universal (Fat) framework

APS SDK is a universal (Fat) framework that includes architectures for both the simulator and the device. Apple does not allow you to upload applications that are using the fat framework; so if you are not handling this on your own, please see the following steps.

We have generated a script that will extract our SDK to fit the correct architecture. The script will take care of converting multi-arch frameworks into thin frameworks within an application product.

- Open your Xcode project and under Build Phases, click the plus button at the top left corner.
- Add “Run Script” to the list and drag this line to the top, below “Target Dependencies.”
- Copy the script from the “Fat2Thin.sh” file provided in the APS project that you have downloaded.
- Paste this script into the “Run Script” section.

## Set your application key

You must set your application key in order to receive ads. This allows APS to track your impressions and clicks, and associate them with your account. You should have your app call the DTBAds setAppKey() method on every app start using the application key. We recommend adding this call in your AppDelegate’s didFinishLaunchingWithOptions() method.

Here’s an example of setAppKey() in didFinishLaunchingWithOptions()

```objc
#import <DTBiOSSDK/DTBiOSSDK.h>
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
  [[DTBAds sharedInstance] setAppKey: @"your_app_id"];
  return YES;
}
```

- Pass MRAID info (required). Choose one depending on your ad server:

```objc
//For Google Ad Manager
[DTBAds sharedInstance].mraidPolicy = DFP_MRAID;
```

```objc
//For MoPub Orders Tab
[DTBAds sharedInstance].mraidPolicy = MOPUB_MRAID;
```

```objc
//For Other Ad Servers
[DTBAds sharedInstance].mraidPolicy = CUSTOM_MRAID;
//Pass in the MRAID versions your ad server SDK version support
[DTBAds sharedInstance].mraidCustomVersions = @[@"1.0", @"2.0", @"3.0"];
```

- For Geo Location Tracking:

```objc
[[DTBAds sharedInstance] setUseGeoLocation:YES];
```

If your app does not ask for user geo location, the SDK won’t send it even with setUseGeoLocation enabled. If you want to send geo location to us, please add location request code in your app.

- To see the logs in details. You can use DTBAds setLogLevel method:

```objc
[[DTBAds sharedInstance] setLogLevel:DTBLogLevelAll];
```

- To enable testing mode: DTBAds setTestMode:

```objc
[[DTBAds sharedInstance] setTestMode:YES];
```

Do not forget to remove setTestMode() in production, as the test ads are not eligible for monetization.
