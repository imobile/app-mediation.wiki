※以下の文書はAmazon Publisher ServicesのドキュメントをAmazonの許諾を得て転載したものです。

# AdMob

## Adding Interstitials on AdMob

Before you start, make sure to include APSAdMobAdapter.framework into your project. Please refer to the [iOS SDK initialization](https://github.com/imobile/app-mediation/wiki/Amazon_iOS_Initialization) page for more information.

To add an interstitial ad:

- Once an APS ad is returned to the user, the onSuccess() method will execute passing in a DTBAdResponse object.
- The DTBAdResponse object will contain amznSlots and mediationHints.
- Instantiate GADCustomEventExtras and pass in amznSlots and mediationHints.
- Instantiate GADRequest and register the ad network extras.
- Send Google Ad Request.

```objc
// ViewController.m
#import "ViewController.h"

@implementation ViewController

...

#pragma mark - <DTBAdCallback>
- (void)onFailure: (DTBAdError)error {
    NSLog(@"Failed to load ad :(");
    /**Please implement the logic to send ad request without our parameters if you want to
     show ads from other ad networks when APS ad request fails**/
}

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
 
    // Make a request with GADInterstitial 
    googleInterstitial = [[GADInterstitial alloc] initWithAdUnitID:googleAdUnitId];
    [googleInterstitial loadRequest:request];
}
@end
```

- Check if the ad is ready, then display it.

```objc
- (void)showInterstitialAd {
  if (googleInterstitial.isReady){
   [googleInterstitial presentFromRootViewController:self];
  }
}
```

**Note:**

- If the ad request fails, onFailure() will be called with an error object. Here you can make an ad request to your ad mediator.
- Each time you want to show an interstitial ad, you will need to preload it. The best place to request for another interstitial ad is in the interstitialDidDismissScreen: method on GADInterstitialDelegate. This is so that the next interstitial ad starts loading as soon as the previous one is dismissed. By preloading another interstitial immediately after the previous one is dismissed, your app is prepared to show an interstitial again at the next logical break point.
- If you haven’t set up line items in your AdMob account at this point, please refer to Setting up Custom Events in AdMob. （※アイモバイル註：この作業は弊社営業担当が実施します）
- For testing, use the following test ids:
    - Amazon app key: b478e6a7750d4bcc8d4a4e53c04d6fab
    - Amazon interstitial slot uuid: d9222a4c-c39b-41cb-8d1b-bc1d16674848
    - AdMob ad unit id: ca-app-pub-8104633956190749/7225184482
- Build and run the app. You will see a test interstitial ad.

![mmb_interstitial_example-1](https://user-images.githubusercontent.com/1284776/69039513-63a94600-0a2f-11ea-889d-1ef2b1ee58b3.png)
