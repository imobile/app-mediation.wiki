# Amazon (iOS)

※以下の文書はAmazonの許諾を得て、Amazon Publisher ServicesのAdMob Integration Guideを転載したものです。

## iOS

The APS Mobile Ads API for iOS requires iOS 9 or later.

### 1. Incorporate the API into your project

You need to add both SDK and the adapters to your project:

1. Unzip the integration package. Drag and drop DTBiOSSDK.framework into your project. Go to project->General->Embedded Binaries and add DTBiOSSDK.framework.
2. Drag and drop APSAdMobAdapter.framework into your project. Go to project->General->Embedded Binaries and add APSAdMobAdapter.framework.

#### Handling APS Universal (Fat) Framework

**（※アイモバイル註）以下の作業を行わないとアプリをストアにアップロードすることができません。必ず実施してください。**

APS SDK is a universal (Fat) framework that includes architectures for both the simulator and the device. Apple does not allow you to upload applications that are using the fat framework; so if you are not handling this on your own, please see the following steps.

We have generated a script that will extract our SDK to fit the correct architecture. The script will take care of converting multi-arch frameworks into thin frameworks within an application product.

- Open your Xcode project and under Build Phases, click the plus button at the top left corner.
- Add “Run Script” to the list.
- Copy the script from the “Fat2Thin.sh” file provided in the APS project that you have downloaded.
- Paste this script into the “Run Script” section.

### 2. Set your application Key

You must set your Application Key in order to receive ads. An Application Key ensures ads are associated properly with your account for payment. You should have your app call the `DTBAds setAppKey()` method on every app start using the Application Key. It’s recommended to add this call to your AppDelegate’s `didFinishLaunchingWithOptions` method.

Here’s an example of `setAppKey` in `didFinishLaunchingWithOptions:`

```objc
#import <DTBiOSSDK/DTBiOSSDK.h>
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
  [[DTBAds sharedInstance] setAppKey: @"Your_Amazon_AppId"];
  return YES;
}
```

For Geo-Location Tracking:

```objc
[[DTBAds sharedInstance] setUseGeoLocation:YES];
```

**Note:** If your app does not ask for user geo-location, the SDK won’t send it even with setUseGeoLocation enabled. If you want to send geo-location to us for better targeting and fill rate but your app does not ask for it already, please add the geo-location request code in your app.

To see the detailed logs, you can use the DTBAds setLogLevel method:

```objc
[[DTBAds sharedInstance] setLogLevel:DTBLogLevelAll];
```

To enable test mode, use the DTBAds setTestMode method:

```objc
[[DTBAds sharedInstance] setTestMode:YES];
```

**Note:** Do not forget to remove testing code in production. Ads generated through test mode are not eligible for payment.

### 3. Add the APS ad to your app

Before starting the implementation, please be aware that DTBAdLoader holds a weak reference to DTBAdCallback. If you have the ad request code in a class, make sure your view controller class holds a reference to that class instance. Failure to do so will result in malfunctioning of our SDK. For instance, as shown in the sample app in our SDK package, you will need to declare a MyAdHandler class variable in the ViewController interface. **NOTE:** only a single ad size and slot ID are supported per bid request.

```objc
#import "ViewController.h"
@interface ViewController() {
    MyAdHandler *myHandler;
}
@end
@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    self.myAdHandler = [[MyAdHandler alloc] init];
    [self.myAdHandler loadWithUIViewController:self width:320 height:50 slotUUID:@"YOUR_AMAZON_SLOTID"];
}
```

### 4. Adding banner ads through Objective-C code

Follow the instructions from [Create a GADBannerView](https://developers.google.com/admob/ios/banner#create_a).

In `ViewController.h` file, import DTBiOSSDK by adding `#import <DTBiOSSDK/DTBiOSSDK.h>`

Add DTBAdCallback protocol in your class, since the ad call to APS ad server is made on a background thread. The output is sent to a callback based on the result of the ad request call. Your ViewController.h file should look like the following:

```objc
//ViewController.h
#import <UIKit/UIKit.h>
#import <DTBiOSSDK/DTBiOSSDK.h>

@import GoogleMobileAds;

@interface ViewController : UIViewController<DTBAdCallback>

@property (weak, nonatomic) IBOutlet GADBannerView *bannerView;

@end
```

Load an ad into GADBannerView: The last change needed is to add code into your ViewController.m that loads an ad into the banner view. Your ViewController.m should look like the following

```objc
//ViewController.m
#import "ViewController.h"

@interface ViewController ()
@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    DTBAdSize *size = [[DTBAdSize alloc] initBannerAdSizeWithWidth:320 height:50 andSlotUUID:@"Your_Amazon_SlotId"];
    DTBAdLoader *adLoader = [DTBAdLoader new];
    [adLoader setSizes:size, nil];
    [adLoader loadAd:self];
}

#pragma mark - DTBAdCallback
- (void)onFailure: (DTBAdError)error {
    NSLog(@"Failed to load ad :(");
    /**Please implement the logic to send ad request to AdMob if you want to
     show ads from other ad networks when APS fails**/
}
- (void)onSuccess: (DTBAdResponse *)adResponse {
    NSString *amznSlots = adResponse.amznSlots;
    // NSDictionary with APS Information
    NSDictionary *mediationHints = [adResponse mediationHints];

    // Create Google's Extra Object
    GADCustomEventExtras *extras = [[GADCustomEventExtras alloc] init];

    // Set the mediationHints Dictionary to Google's extra object with the amznSlots label
    [extras setExtras:mediationHints forLabel:amznSlots];
 
    // Create Google's Request object
    GADRequest *request = [GADRequest request];    

    // Register Google's extra to the request.
    [request registerAdNetworkExtras:extras];

    // Make a request 
    [googleBannerView loadRequest:request];
}
@end
```

**Note:**

- If the ad request fails, onFailure will be called with the cause of failure; otherwise onSuccess will be called.
- It’s important to registerAdNetworkExtras for us. Failing to do so will result in ads failing to render.
- The bids are valid for 10min. If you try to render ads after 10min window, the ad will fail to load.
- If you have ad slots that auto refresh ads, please refer to [Auto Refresh of Ads](#6-auto-refresh-of-ads) section for ads auto-refresh handling.

Build and run the app. If our test mode is ON, you’ll see an APS test banner ad at the bottom of the screen. Here is one example:

![mmb_banner_example-1](https://user-images.githubusercontent.com/1284776/67655933-b1351480-f995-11e9-9924-33da6cbd7f89.jpg)

### 5. Adding Smart Banner ads

If you are using AdMob’s [Smart Banner](https://developers.google.com/admob/ios/banner#smart_banners), you must define the DTBSlotGroup in the App Delegate. This will allow you to make one APS bid request for either 320×50 or 728×90.

In your App Delegate didFinishLaunchingWithOptions method, instantiate the DTBSlotGroup object. Give a unique name to the slot group (e.g. @”Your_SlotGroup_Name”) so that this can be retrieve later when calling DTBAdLoader. NOTE: If its is not set, it will be set to @”default”.

Add the 320×50 and the 728×90 slots by passing the width, height, and the corresponding slotId. A mismatch between the width, height, and slotId will result in an error.

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    ...    
    // Smart Banner Only
    /*** 
     Give a unique name to the slot group (e.g. “Your_SlotGroup_Name”) so that this 
     can be retrieved later when instantiating the DTBAdRequest.
    ***/

    DTBSlotGroup *group = [[DTBSlotGroup alloc] initWithName:@"Your_SlotGroup_Name"];
    [DTBAds.sharedInstance addSlotGroup:group];

    /***
     Add your 320x50 and 728x90 slots to the slot group.
    ***/
   
    DTBAdSize *size = [[DTBAdSize alloc] initBannerAdSizeWithWidth:320 
                                         height:50 andSlotUUID:@"Your_Amazon_SlotId_320x50"];
    [group addSize:size];

    size = [[DTBAdSize alloc] initBannerAdSizeWithWidth:728 
                                         height:90 andSlotUUID:@"Your_Amazon_SlotId_728x90"];
    [group addSize:size];

     return YES;
}
```

In your View Controller, you’ll need to:

- Instantiate the DTBAdLoader object, and set the slot group using the setSlotsGroup method. The slot group name must correspond with the name set in App Delegate.
- Call loadSmartBanner and pass in the class that implements <DTBAdCallBack>. The following <DTBAdCallback> methods must be defined to handle each APS bid response:
    - onSuccess – It is similar to the standard banner ad. The only difference is in the mediationHints method. Pass in YES to the method to indicate that this is for a Smart Banner ad.
    - onFailure – Send a request to Google without any APS information.

```objc
// ViewController.m

@interface ViewController()<DTBAdCallback>
@end

@implementation ViewController
- (void)viewDidLoad{
      [super viewDidLoad];
      DTBAdLoader* adLoader = [DTBAdLoader new];
      [adLoader setSlotGroup:@"Your_SlotGroup_Name"];
      [adLoader loadSmartBanner:self];
}

- (void)onFailure: (DTBAdError)error {
     NSLog(@"Failed to load banner ad :(");
      /**
        Please implement the logic to send ad request to AdMob if you want 
        to show ads from other ad networks when APS ad request fails
      **/
      GADRequest *request = [GADRequest request];
      [googleBannerView loadRequest:request];
}
- (void)onSuccess: (DTBAdResponse *)adResponse {
      NSLog(@"Loading banner ad");
      NSString *amznSlots = adResponse.amznSlots;

      //NSObject with APS Information
      //mediationHints method takes in a BOOL isSmart - is it a smart banner?
      NSDictionary *mediationHints = [adResponse mediationHints:YES];

      // Create Google's Extra Object
      GADCustomEventExtras *extras = [[GADCustomEventExtras alloc] init];

      // Set the mediationHints Dictionary to Google's extra object with the amznSlots label
      [extras setExtras:mediationHints forLabel:amznSlots];

      // Create Google's Request object
      GADRequest *request = [GADRequest request];

      // Register Google's extra to the request.
      [request registerAdNetworkExtras:extras];

      // Make a request 
      [googleBannerView loadRequest:request];
}
@end
```

### 6. Auto refresh of ads

The ads can be auto-refreshed by setting the following property on DTBAdLoader. The default value is 60 seconds:

```objc
[adLoader setAutoRefresh]
```

If you want to use custom durations for auto refresh, provide the value in seconds (say 45 seconds) as follows. The minimum auto refresh time supported is 20 seconds. Anything lower than 20 seconds will fall back to our default 60 seconds:

```objc
[adLoader setAutoRefresh:45]
```

Don’t forget to stop auto refresh. Recommended places for stopping auto refresh are viewDidUnload and viewDidDisappear. Please note that improper handling of auto refresh may result in impression discrepancy.

```objc
[adLoader stop]
```

**Note:**

- It is important to stop auto refresh of ads and clean up resources of DTBAdLoader. Auto refresh of ads will continue if it is not stopped explicitly and cause unwanted behaviors and low impression counts.
- Set property of auto refresh before loadAd call. A single instance of DTBAdLoader can be used only for one loadAd call, and cannot be reused once stop() is called.
- You should avoid initiating new adViews in onSuccess and onFailure callback. This may result in memory leak since the views are stacked on top of each other. You may consider clear the views before adding new views.
- It’s recommended to disable auto refresh of ads in AdMob to avoid conflicts with our auto-refresh.

### 7. Adding interstitial ads through Objective-C code

Interstitial ads are full screen ads that are overlaid on top of an application. They are generally displayed at natural app transition points such as in between game levels. The recommended lifecycle for a GADInterstitial is to preload it when the app starts and show it at an appropriate time in your app when it’s ready. **NOTE:** only a single ad size and ad slot ID are supported per bid request.

Import DTBiOSSDK and Adapter class. Add the DTBAdCallback protocol and the GADInterstitial property in your UIViewController class in ViewController.h:

```objc
//ViewController.h
#import <UIKit/UIKit.h>
#import <DTBiOSSDK/DTBiOSSDK.h>

@import GoogleMobileAds;

@interface ViewController : UIViewController<DTBAdCallback>

@property GADInterstitial *interstitial;

@end
```

Then in your ViewController.m, initialize a DTBInterstitial property and load it with an ad

```objc
//ViewController.m
#import "ViewController.h"
@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    DTBAdSize *size = [[DTBAdSize alloc] initInterstitialAdSizeWithSlotUUID:@"Your_Amazon_SlotId"];
    DTBAdLoader *adLoader = [DTBAdLoader new];
    [adLoader setSizes:size, nil];
    [adLoader loadAd:self];
}

#pragma mark - DTBAdCallback
- (void)onFailure: (DTBAdError)error {
    NSLog(@"Failed to load interstitial ad :(");
   /**Please implement the logic to send ad request to AdMob if you want to
     show ads from other ad networks when APS ad request fails**/
}

//If interstitial bid is successfully returned, send the response to AdMob
- (void)onSuccess: (DTBAdResponse *)adResponse {
    NSString *amznSlots = adResponse.amznSlots;

    // NSDictionary with APS Information
    NSDictionary *mediationHints = [adResponse mediationHints];

    // Create Google's Extra Object
    GADCustomEventExtras *extras = [[GADCustomEventExtras alloc] init];

    // Set the mediationHints Dictionary to Google's extra object with the amznSlots label
    [extras setExtras:mediationHints forLabel:amznSlots];

    // Create Google Request object
    GADRequest *request = [GADRequest request];

    // Register Google's extra to the request.
    [request registerAdNetworkExtras:extras];
 
    // Make a request
    [googleInterstitial loadRequest:request];
} 
@end
```

**Note:**

- If the ad request fails, onFailure will be called with the cause of failure; otherwise onSuccess will be called.
- It’s important to registerAdNetworkExtras for us. Failing to do so will result in ads failing to render.
- When you are ready to show the interstitial, check if it’s ready before attempting to display it. Here’s an example of showing the interstitial when a game is over. The app must explicitly call this method at the appropriate time.

```objc
- (void)gameOver {
  if ([self.interstitial isReady]){
   [self.interstitial presentFromRootViewController:self];
  }
  // Rest of game over logic goes here.
}
```

Each time you want to show an interstitial, you need to preload it. The best place to allocate another interstitial is in the interstitialDidDismissScreen: method on GADInterstitialDelegate, so that the next interstitial starts loading as soon as the previous one is dismissed. You may even consider breaking out interstitial initialization into its own helper method. By preloading another interstitial immediately after the previous one is dismissed, your app is prepared to show an interstitial again at the next logical break point. Please note that the bid is valid for 10min. If you are trying to render the ad after 10 min, you will see a blank ad.

Build and run the app. You’ll see an interstitial ad:

![mmb_interstitial_example-1](https://user-images.githubusercontent.com/1284776/67655963-ca3dc580-f995-11e9-9e79-3f4e470b04c3.png)
