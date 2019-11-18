※以下の文書はAmazon Publisher ServicesのドキュメントをAmazonの許諾を得て転載したものです。

# Interstitial Ads for iOS

Interstitial ads are full screen ads that overlay on top of an application. They are generally displayed at transitional points such as in between game levels. The recommended lifecycle for an interstitial ad is to preload it when the app starts and then show it at an appropriate time when it’s ready.

To add interstitial ads:

- In ViewController.h file, import DTBiOSSDK by adding #import <DTBiOSSDK/DTBiOSSDK.h>
- Implement DTBAdCallback protocol into your class and set up the onSuccess and the onFailure methods. Once APS returns a response, either the onSuccess or the onFailure method will execute. Your ViewController.h file should look like the following:

```objc
#import <UIKit/UIKit.h>
#import <DTBiOSSDK/DTBiOSSDK.h>

@interface ViewController : UIViewController<DTBAdCallback>

@end
```

- In the ViewController.m file, make a request to APS. To do so, create an instance of DTBAdSize by calling the [[DTBAdSize alloc] initInterstitialAdSizeWithSlotUUID:] method and pass in your slotUUID.
- Instantiate DTBAdLoader and set the size to the DTBAdSize object that you defined.
- Call loadAd() to request APS for a bid.
- Only a single ad size and slotUUID is supported per bid request.

```objc
//ViewController.m
#import "ViewController.h"
@implementation ViewController
- (void)viewDidLoad {
    [super viewDidLoad];
    DTBAdSize *size = [[DTBAdSize alloc] initInterstitialAdSizeWithSlotUUID:@"YOUR_SLOT_UUID"];
    DTBAdLoader *adLoader = [DTBAdLoader new];
    [adLoader setSizes:size, nil];
    [adLoader loadAd:self];
}

#pragma mark - DTBAdCallback
- (void)onFailure: (DTBAdError)error {
    NSLog(@"Failed to load interstitial ad :(");
   /**Please implement the logic to send ad request without our parameters if you want to
     show ads from other ad networks when Amazon ad request fails**/
}

- (void)onSuccess: (DTBAdResponse *)adResponse {
   /**Build the ad request to your ad server. This portion will differ depending on your 
     ad server**/
}
@end
```
