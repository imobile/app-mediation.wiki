# Banners

## Creating a Banner

To load a banner, call the following using your ad unit and desired banner position:

```cs
string bannerAdUnitId = "YOUR_BANNER_AD_UNIT_ID"; // Retrieve the id from your account

public void InitializeBannerAds()
{
    // Banners are automatically sized to 320x50 on phones and 728x90 on tablets
    // You may use the utility method `MaxSdkUtils.isTablet()` to help with view sizing adjustments
    MaxSdk.CreateBanner(bannerAdUnitId, MaxSdkBase.BannerPosition.BottomCenter);

    // Set background or background color for banners to be fully functional
    MaxSdk.SetBannerBackgroundColor(bannerAdUnitId, <YOUR_BANNER_BACKGROUND_COLOR>);
}
```

## Displaying a Banner

To show a banner ad, call the following:

```cs
MaxSdk.ShowBanner(bannerAdUnitId);
```

To hide a banner ad, call the following:

```cs
MaxSdk.HideBanner(bannerAdUnitId);
```