※以下の文書はAmazon Publisher ServicesのドキュメントをAmazonの許諾を得て転載したものです。

# Interstitial Ads for Android

Interstitial ads are full screen ads that overlay on top of an application. They are generally displayed at transitional points such as in between game levels. The recommended lifecycle for an interstitial ad is to preload it when the app starts and then show it at an appropriate time when it’s ready.

To add interstitial ads:

- In the Activity, make a request to APS. To do so, create an instance of DTBAdSize, and insert the ad size and the slotUUID.
- Instantiate DTBAdRequest, and set the size to the DTBAdSize object that you defined.
- Call loadAd() to request APS for a bid.
- Only a single ad size and slotUUID is supported per bid request.

```java
final DTBAdRequest loader = new DTBAdRequest();
loader.setSizes(new DTBAdSize.DTBInterstitialAdSize(YOUR_INTERSTITIAL_UUID));
loader.loadAd(new DTBAdCallback() {
    @Override
    public void onFailure(AdError adError) {
        Log.e("APP", "Failed to load the interstitial ad" + adError.getMessage());
        /** Please implement the logic to send ad request without our parameters
            if you want to show ads from other ad networks when Amazon ad request fails **/
    }

    @Override
    public void onSuccess(DTBAdResponse dtbAdResponse) {
        /** Append the APS bid parameters to your ad server request. This portion will differ depending on your 
     ad server**/
    }
});
```
