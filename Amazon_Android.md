# Amazon (Android)

※以下の文書はAmazonの許諾を得て、Amazon Publisher ServicesのAdMob Integration Guideを転載したものです。

## Android

The APS Mobile Ads API for Android requires Android 4.4 (KitKat API 19) or later and assumes you have Android Studio installed with Android Development Tools (ADT) Plugin. We require Java 8. Familiarity with Android development is also required.

### 1. Incorporate the SDK and adapter into your project

For DTBAndroidSDK to work properly it needs APS and Google AdMob API in your App.

- To integrate Google AdMob API in your app, follow instructions on [AdMob Android quick start](https://developers.google.com/admob/android/quick-start). Go through the steps to successfully display a banner or interstitial.
- Extract DTBAndroidSDK.aar and APSAdMobAdapter.aar from the downloaded SDK package
- Add both aar files to your app
    - File->New->New Module, choose “Import .JAR/.AAR Package” in the pop up dialog
    - In the new dialog box, find DTBAndroidSDK.aar location and import it. Repeat this process for APSAdMobAdapter.aar.
    - Go to File->Project Structure->app->Dependencies, add both aar files as dependencies

![mmb_ad_import_sdk](https://user-images.githubusercontent.com/1284776/67650068-bfc40180-f97e-11e9-9eaf-f1405bb6f5f3.png)

### 2. Add permissions/activities to the Android Manifest and initialize the APS SDK

Add following permissions to the Manifest (INTERNET, ACCESS_WIFI_STATE and ACCESS_NETWORK_STATE are required)

```xml
  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
  <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```

Include following activity to your application:

```xml
  <activity android:name="com.amazon.device.ads.DTBInterstitialActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
  <activity android:name="com.amazon.device.ads.DTBAdActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
```

You must set your Application Key in order to receive ads. An Application Key ensures ads are associated properly with your account for payment.

```java
AdRegistration.getInstance("Your_Amazon_AppId", getApplicationContext());
```

For Geo Location Targeting:

```java
AdRegistration.useGeoLocation(true);
```

**Note:** If your app does not ask for user geo location, the SDK won’t send it even with useGeoLocation enabled. If you want to send geo location to us for better targeting and fill rate but your app does not ask for it already, please add location request code in your app.

To see the logs in details:

```java
AdRegistration.enableLogging(true);
```

To enable testing mode:

```java
AdRegistration.enableTesting(true);
```

**Note:** Do not forget to remove testing code in production. Ads generated through test mode are not eligible for payment.

### 3. Adding banner ads

Follow the instructions from [AdMob Banner Ads](https://developers.google.com/admob/android/banner). **NOTE:** only one ad size and UUID supported per bid request

Load ad in the MainActivity class.

```java
final DTBAdRequest loader = new DTBAdRequest();
loader.setSizes(new DTBAdSize(Your_Slot_Width, Your_Slot_Height, "Your_Amazon_SlotID"));
loader.loadAd(new DTBAdCallback() {

    // No APS bid returned
    @Override
    public void onFailure(AdError adError) {
        Log.e("AdError", "Oops banner ad load has failed: " + adError.getMessage());
       /*** 
        Please implement the logic to send ad request without our parameters if 
        you want to show ads from other ad networks when APS request fails
        ***/
    }

    // APS bid returned
    @Override
    public void onSuccess(DTBAdResponse dtbAdResponse) {
      // Find the adMob adView you have created
      adView = findViewById(R.id.adView);

      // Add bid parameters to Bundle
      Bundle bundle = dtbAdResponse.getRenderingBundle();

      // Append bid parameters to AdMob request
      @SuppressWarnings("unchecked")
      AdRequest request = new AdRequest.Builder().addCustomEventExtrasBundle(AmazonCustomBannerEvent.class, bundle).build();
      // Make request to AdMob
      adView.loadAd(request); 
    } 
});
```

**Note:** If you have ad slots that auto refresh ads, please refer to the [Auto Refresh of Ads](#5-auto-refresh-of-ads) section for ads auto-refresh handling.

Build and run the app. If our test mode is ON, you’ll see an APS test banner ad at the bottom of the screen. Here is one example:

![mmb_banner_example-1](https://user-images.githubusercontent.com/1284776/67650107-f00ba000-f97e-11e9-87fa-49121d5e3fa5.jpg)

### 4. Adding Smart Banner ads

If you’re using AdMob’s [Smart Banner](https://developers.google.com/admob/android/banner#smart_banners), you must define the AdRegistration.SlotGroup object. This will allow you to make one APS bid request for either 320×50 or 728×90 without calling the DTBAdRequest.setSizes() function for each size.

It’s recommended to set it right after the APS SDK initialization and you can reuse the same SlotGroup for different Smart Banner slots

- Instantiate the AdRegistration.SlotGroup object. Give a unique name to the SlotGroup (e.g. “Your_SlotGroup_Name”) so that this can be retrieved later when instantiating the DTBAdRequest. **NOTE:** If this is left blank, the slot group name will be “default.”
- Add the 320×50 and 728×90 slots by passing the width, height, and corresponding slotID. A mismatch between the width, height, and slotID will result in an error.

```java
@Override
protected void onCreate(Bundle savedInstanceState) {

  super.onCreate(savedInstanceState);
  setContentView(R.layout.activity_main);

  /*** 
  Give a unique name to the SlotGroup (e.g. “Your_SlotGroup_Name”) so that this can be 
  retrieved later when instantiating the DTBAdRequest.
   ***/ 
  AdRegistration.SlotGroup group = new AdRegistration.SlotGroup("Your_SlotGroup_Name");

  /***
  Add your 320x50 and 728x90 slots to the slot group.
   ***/
  group.addSlot(new DTBAdSize(320, 50, "Your_Amazon_320x50_SlotId"));
  group.addSlot(new DTBAdSize(728, 90, "Your_Amazon_728x90_SlotId"));
  AdRegistration.addSlotGroup(group);
}
```

In your Smart Banner Activity, you’ll need to:

- Instantiate the DTBAdRequest object, and set the slot group using the DTBAdRequest.setSlotGroup() function. The slot group name must correspond with the name set earlier.
- Request for an APS bid by calling the DTBAdRequest.loadSmartBanner() function and passing the DTBAdCallBack() object.

The following DTBAdCallBack() methods must be defined to handle each APS bid response:

- onSuccess() – APS returns a bid
    - Define a Bundle object, and append the APS bid parameters using DTBAdResponse.getRenderingBundle()
    - Instantiate the AdMob AdRequest object, and pass the AmazonCustomBannerEvent class and the newly defined Bundle as custom event extras
    - Call AdMob’s loadAd() function to make the AdMob ad request
- onFailure() – APS doesn’t return a bid
    - Call AdMob’s loadAd() function as usual without appending the APS bid parameters. This will ensure the AdMob request will proceed even if APS doesn’t bid.

```java
final DTBAdRequest loader = new DTBAdRequest();

// Reference to the slot group instantiated in MainActivity.java
loader.setSlotGroup("Your_SlotGroup_Name");

try {
  loader.loadSmartBanner(new DTBAdCallback() {

    // No APS bid returned
    @Override
    public void onFailure(AdError adError) {
    Log.e("APP", "Failed to load the ad" + adError.getMessage());
    /*** 
    Please implement the logic to send ad request without our parameters if you want to
    show ads from other ad networks when APS ad request fails
     ***/
    }
 
    // APS bid returned - send custom event info to AdMob in ad request
    @Override
    public void onSuccess(DTBAdResponse dtbAdResponse) {
      // Find the adMob smart banner view you have created
      smartAdView = findViewById(R.id.smartAdView);

      // Pass 'true' to getRenderingBundle() to indicate this is a Smart Banner; add bid parameters to bundle
      Bundle bundle = dtbAdResponse.getRenderingBundle(true);

      // Append bid parameters to AdMob request
      @SuppressWarnings("unchecked")
      AdRequest request = new AdRequest.Builder().addCustomEventExtrasBundle(AmazonCustomBannerEvent.class, bundle).build();

      // Make request to AdMob
      smartAdView.loadAd(request);
    }
  });
} catch (DTBLoadException ex) {
  Log.e("APP", "Failed to load the ad" + ex.getMessage());
}
```

**Note:** If you have ad slots that auto refresh ads, please refer to the [Auto Refresh of Ads](#5-auto-refresh-of-ads) section for ads auto-refresh handling.

Build and run the app. If our test mode is ON, you’ll see an APS test banner ad at the bottom of the screen. Here is one example:

![mmb_banner_example-1](https://user-images.githubusercontent.com/1284776/67650130-14677c80-f97f-11e9-9c61-2f52fb578b03.jpg)

### 5. Auto refresh of ads

The ads can be auto-refreshed by setting the following method on DTBAdLoader. The default value is 60 seconds:

```java
loader.setAutoRefresh();
```

If you want to use custom durations for auto refresh, provide value in seconds (say 45 seconds) as follows. The minimum auto refresh time supported is 20 seconds. Anything lower than 20 seconds will fall back to our default 60 seconds :

```java
loader.setAutoRefresh(45);
```

Don’t forget to stop auto refresh. Recommended places for stopping auto refresh are the Activity’s onStop() and onDestroy() (and onPause() based on implementation). Please note that improper handling of auto refresh may result in impression discrepancy.

```java
loader.stop();
```

**Note:**

- It is important to stop auto refresh of ads and clean up resources of DTBAdLoader. Auto refresh of ads will continue if it is not stopped explicitly and cause unwanted behaviors and low impression counts.
- Set property of auto refresh before loadAd call. A single instance of DTBAdLoader can be used only for one loadAd call, and cannot be reused once stop() is called.
- You should avoid initiating new adViews in onSuccess and onFailure callback. This may result in memory leak since the views are stacked on top of each other. You may consider clear the views before adding new views.
- It’s recommended to disable auto refresh of ads in AdMob to avoid conflicts with our auto-refresh.

### 6. Adding interstitial ads

Interstitial ads are full screen ads that are overlaid on top of an application. They are generally displayed at natural app transition points such as in between game levels. The recommended lifecycle for a AdMob Interstitial is to preload it when the app starts, and show it at an appropriate time in your app when it’s ready.

Add the following code in the MainActivity class. NOTE: only one ad size and UUID supported per bid request.

```java
final DTBAdRequest loader = new DTBAdRequest();
loader.setSizes(new DTBAdSize.DTBInterstitialAdSize("Your_Amazon_Interstitial_SlotID"));
loader.loadAd(new DTBAdCallback() {
  @Override
  public void onFailure(AdError adError) {
    Log.e("APP", "Failed to get the interstitial ad from Amazon" + adError.getMessage());
   /*** 
    Please implement the logic to send ad request without our parameters if
    you want to show ads from other ad networks when APS request fails
    ***/
  } 
    
  @Override
  public void onSuccess(DTBAdResponse dtbAdResponse) { 

    // Add bid parameters to bundle
    Bundle bundle = dtbAdResponse.getRenderingBundle();

    // Append bid parameters to AdMob request
    AdRequest adRequest = new AdRequest.Builder().addCustomEventExtrasBundle(AmazonCustomInterstitialEvent.class, bundle).build();

    // Make request to AdMob
    interstitialAd.loadAd(adRequest);
    AmazonCustomInterstitialEvent.setAdMobInterstitial(interstitialAd);
  } 
});
```

When you are ready to show an interstitial, check if it’s ready before attempting to display it. The app must explicitly call this method at the appropriate time. Please refer to [AdMob interstitial ads integration](https://developers.google.com/admob/android/interstitial) for more information

```java
  if (interstitialAd.isLoaded()) {
    interstitialAd.show();
  } else {
    Log.d("TAG", "The interstitial wasn't loaded yet.");
  }
```

Each time you want to show an interstitial, you need to preload it. The best place to allocate another interstitial is in the onAdClosed() method on the AdListener object, so that the next interstitial starts loading as soon as the previous one is dismissed. You may even consider breaking out interstitial initialization into its own helper method. By preloading another interstitial immediately after the previous one is dismissed, your app is prepared to show an interstitial again at the next logical break point. Please be noted that the bid is valid for 10min. If you are trying to render the ad after 10 min, you will see a blank ad.

The interstitial ad looks like the following:

![mmb_interstitial_example-1](https://user-images.githubusercontent.com/1284776/67650168-33fea500-f97f-11e9-9ba3-466a17afff95.png)
