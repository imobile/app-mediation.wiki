# Interstitials

## Loading an interstitial

Attach the following listeners and load the first interstitial:

```cs
string interstitialAdUnitId = "YOUR_INTERSTITIAL_AD_UNIT_ID";
int retryAttempt;

public void InitializeInterstitialAds()
{
    // Attach callback
    MaxSdkCallbacks.OnInterstitialLoadedEvent += OnInterstitialLoadedEvent;
    MaxSdkCallbacks.OnInterstitialLoadFailedEvent += OnInterstitialFailedEvent;
    MaxSdkCallbacks.OnInterstitialAdFailedToDisplayEvent += InterstitialFailedToDisplayEvent;
    MaxSdkCallbacks.OnInterstitialHiddenEvent += OnInterstitialDismissedEvent;

    // Load the first interstitial
    LoadInterstitial();
}

private void LoadInterstitial()
{
    MaxSdk.LoadInterstitial( interstitialAdUnitId );
}

private void OnInterstitialLoadedEvent(string adUnitId)
{
    // Interstitial ad is ready to be shown. MaxSdk.IsInterstitialReady(interstitialAdUnitId) will now return 'true'

    // Reset retry attempt
    retryAttempt = 0;
}

private void OnInterstitialFailedEvent(string adUnitId, int errorCode)
{
    // Interstitial ad failed to load 
    // We recommend retrying with exponentially higher delays up to a maximum delay (in this case 64 seconds)

    retryAttempt++;
    double retryDelay = Math.Pow(2, Math.Min(6, retryAttempt));
    
    Invoke("LoadInterstitial", (float) retryDelay);
}

private void InterstitialFailedToDisplayEvent(string adUnitId, int errorCode)
{
    // Interstitial ad failed to display. We recommend loading the next ad
    LoadInterstitial();
}

private void OnInterstitialDismissedEvent(string adUnitId)
{
    // Interstitial ad is hidden. Pre-load the next ad
    LoadInterstitial();
}
```

## Showing an interstitial ad

To show an interstitial ad, call the following:

```cs
if ( MaxSdk.IsInterstitialReady(interstitialAdUnitId) )
{
    MaxSdk.ShowInterstitial(interstitialAdUnitId);
}
```