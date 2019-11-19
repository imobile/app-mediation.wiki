※以下の文書はAmazon Publisher ServicesのドキュメントをAmazonの許諾を得て転載したものです。

# AdMob

## Adding Interstitials on AdMob

Before you start, be sure to download the APS AdMob SDK and include the APSAdMobAdapter.aar adapter into your project. Please refer to the [Android SDK initialization](https://github.com/imobile/app-mediation/wiki/Amazon_Android_Initialization) page for more information.

To add an interstitial ad:

- Once an APS ad is returned to the user, the onSuccess() method will execute passing in a DTBAdResponse object.
- The DTBAdResponse object’s getRenderingBundle() method contains the necessary APS bid information.
- Use AdMob’s addCustomEventExtrasBundle() method to pass in the AmazonCustomInterstitialEvent adapter name and the Bundle object with the APS bid information.
- Call AdMob’s loadAd() function to send the AdMob ad request.

```java
final DTBAdRequest loader = new DTBAdRequest();
loader.setSizes(new DTBAdSize.DTBInterstitialAdSize("Your_Amazon_Interstitial_SlotID"));
loader.loadAd(new DTBAdCallback() {

  // No APS bid returned
  @Override
  public void onFailure(AdError adError) {
    Log.e("APP", "Failed to get the interstitial ad from Amazon" + adError.getMessage());
   /*** 
    Please implement the logic to send an ad request without our parameters if
    you want to show ads from other ad networks when APS request fails.
    ***/
  } 
    
  // APS bid returned
  @Override
  public void onSuccess(DTBAdResponse dtbAdResponse) { 

    // Add bid parameters to Bundle
    Bundle bundle = dtbAdResponse.getRenderingBundle();

    // Append bid parameters to AdMob request
    AdRequest adRequest = new AdRequest.Builder().addCustomEventExtrasBundle(AmazonCustomInterstitialEvent.class, bundle).build();

    // Make request to AdMob
    interstitialAd.loadAd(adRequest);
    AmazonCustomInterstitialEvent.setAdMobInterstitial(interstitialAd);
  } 
});
```

- Check if the ad is ready, then display it.

```java
    if (interstitialAd.isLoaded()) {
      interstitialAd.show();
    } else {
      Log.d("TAG", "The interstitial wasn't loaded yet.");
    }
```

**Note:**

- If the ad request fails, onFailure() will be called with an error object. Here you can send an ad request to your ad mediator.
- Each time you want to show an interstitial ad, you will need to preload it. The best place to request for another interstitial ad is in the onAdClosed() method on the AdListener object. This is so that the next interstitial ad starts loading as soon as the previous one is dismissed. By preloading another interstitial immediately after the previous one is dismissed, your app is prepared to show an interstitial again at the next logical break point.
- If you haven’t set up line items in your AdMob account at this point, please refer to Setting up Custom Events in AdMob. （※アイモバイル註：この作業は弊社営業担当が実施します）
- For testing, use the following test ids:
    - Amazon app key: b478e6a7750d4bcc8d4a4e53c04d6fab
    - Amazon interstitial slot uuid: d9222a4c-c39b-41cb-8d1b-bc1d16674848
    - AdMob ad unit id: ca-app-pub-8104633956190749/2164429491
- Build and run the app. You will see a test interstitial ad.

![mmb_interstitial_example-1](https://user-images.githubusercontent.com/1284776/69136125-a0dc0980-0afd-11ea-81d5-b473ae190c61.png)
