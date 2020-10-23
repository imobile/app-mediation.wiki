# Banners

## Loading and showing banners programmatically

To load a banner ad, create a `MaxAdView` object with your ad unit and call `loadAd()` . To show, add the `MaxAdView` object as a subview of your view hierarchy. You should implement `MaxAdViewAdListener` to be notified when your ad is ready and of other ad-related events.

```java
// Java

public class ExampleActivity extends Activity
        implements MaxAdViewAdListener
{
    private MaxAdView adView;

    void createBannerAd
    {
        adView = new MaxAdView( "YOUR_AD_UNIT_ID", this );
        adView.setListener( this );
    
        // Stretch to the width of the screen for banners to be fully functional
        int width = ViewGroup.LayoutParams.MATCH_PARENT;
    
        // Banner height on phones and tablets is 50 and 90, respectively
        int heightPx = AppLovinSdkUtils.dpToPx( this, (int) getResources().getDimension( R.dimen.banner_height ) );
    
        adView.setLayoutParams( new FrameLayout.LayoutParams( width, heightPx ) );
    
        // Set background or background color for banners to be fully functional
        adView.setBackgroundColor( R.color.background_color );
    
        ViewGroup rootView = findViewById( android.R.id.content );
        rootView.addView( adView );
    
        // Load the ad
        adView.loadAd();
    }

    // MAX Ad Listener
    @Override
    public void onAdLoaded(final MaxAd maxAd) {}

    @Override
    public void onAdLoadFailed(final String adUnitId, final int errorCode) {}

    @Override
    public void onAdDisplayFailed(final MaxAd maxAd, final int errorCode) {}

    @Override
    public void onAdClicked(final MaxAd maxAd) {}

    @Override
    public void onAdExpanded(final MaxAd maxAd) {}

    @Override
    public void onAdCollapsed(final MaxAd maxAd) {}

    @Override
    public void onAdDisplayed(final MaxAd maxAd) { /* DO NOT USE - THIS IS RESERVED FOR FULLSCREEN ADS ONLY AND WILL BE REMOVED IN A FUTURE SDK RELEASE */ }

    @Override
    public void onAdHidden(final MaxAd maxAd) { /* DO NOT USE - THIS IS RESERVED FOR FULLSCREEN ADS ONLY AND WILL BE REMOVED IN A FUTURE SDK RELEASE */ }
}
```

```kotlin
// Kotlin

class ExampleActivity : Activity(), MaxAdViewAdListener
{
    private var adView: MaxAdView? = null

    fun createBannerAd
    {
        adView = MaxAdView("YOUR_AD_UNIT_ID", this)
        adView!!.setListener(this)
    
        // Stretch to the width of the screen for banners to be fully functional
        val width = ViewGroup.LayoutParams.MATCH_PARENT
    
        // Banner height on phones and tablets is 50 and 90, respectively
        val heightPx = AppLovinSdkUtils.dpToPx(this, resources.getDimension(R.dimen.banner_height).toInt())
    
        adView!!.layoutParams = FrameLayout.LayoutParams(width, heightPx)
    
        // Set background or background color for banners to be fully functional
        adView!!.setBackgroundColor(R.color.background_color)
    
        val rootView = findViewById<ViewGroup>(android.R.id.content)
        rootView.addView(adView)
    
        // Load the ad
        adView!!.loadAd()
    }

    // MAX Ad Listener
    override fun onAdLoaded(maxAd: MaxAd) {}

    override fun onAdLoadFailed(adUnitId: String, errorCode: Int) {}

    override fun onAdDisplayFailed(maxAd: MaxAd, errorCode: Int) {}

    override fun onAdClicked(maxAd: MaxAd) {}

    override fun onAdExpanded(maxAd: MaxAd) {}

    override fun onAdCollapsed(maxAd: MaxAd) {}

    override fun onAdDisplayed(maxAd: MaxAd) { /* DO NOT USE - THIS IS RESERVED FOR FULLSCREEN ADS ONLY AND WILL BE REMOVED IN A FUTURE SDK RELEASE */ }
    
    override fun onAdHidden(maxAd: MaxAd) { /* DO NOT USE - THIS IS RESERVED FOR FULLSCREEN ADS ONLY AND WILL BE REMOVED IN A FUTURE SDK RELEASE */ }
}
```

## Loading and showing banners in Layout Editor

Alternatively, you can add MAX banners to your view layout XML:

```xml
<com.applovin.mediation.ads.MaxAdView
    xmlns:maxads="http://schemas.applovin.com/android/1.0"
    maxads:adUnitId="YOUR_AD_UNIT_ID"
    android:background="@color/banner_background_color" <!-- Set background or background color for banners to be fully functional -->
    android:layout_width="match_parent"                 <!-- Stretch to the width of the screen for banners to be fully functional -->
    android:layout_height="@dimen/banner_height"
</com.applovin.mediation.ads.MaxAdView>
```

Declare the base banner height of 50dp in `res/values/attrs.xml` :

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <dimen name="banner_height">50dp</dimen>
</resources>
```

Declare the tablet banner height of 90dp in `res/values-sw600dp/attrs.xml` :

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <dimen name="banner_height">90dp</dimen>
</resources>
```

To hide a banner ad, call the following:

```java
// Java

adView.setVisibility( View.GONE );
adView.stopAutoRefresh();
```

```kotlin
// Kotlin

adView.visibility = View.GONE
adView.stopAutoRefresh()
```

To show a banner ad, call the following:

```java
// Java

adView.setVisibility( View.VISIBLE );
adView.startAutoRefresh();
```

```kotlin
// Kotlin

adView.visibility = View.VISIBLE
adView.startAutoRefresh()
```