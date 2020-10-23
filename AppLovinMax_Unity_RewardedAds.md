# Rewarded Ads

## Loading a rewarded ad

Attach the following listeners and load the first rewarded ad:

```cs
string rewardedAdUnitId = "YOUR_REWARDED_AD_UNIT_ID"
int retryAttempt;

public void InitializeRewardedAds()
{
    // Attach callback
    MaxSdkCallbacks.OnRewardedAdLoadedEvent += OnRewardedAdLoadedEvent;
    MaxSdkCallbacks.OnRewardedAdLoadFailedEvent += OnRewardedAdFailedEvent;
    MaxSdkCallbacks.OnRewardedAdFailedToDisplayEvent += OnRewardedAdFailedToDisplayEvent;
    MaxSdkCallbacks.OnRewardedAdDisplayedEvent += OnRewardedAdDisplayedEvent;
    MaxSdkCallbacks.OnRewardedAdClickedEvent += OnRewardedAdClickedEvent;
    MaxSdkCallbacks.OnRewardedAdHiddenEvent += OnRewardedAdDismissedEvent;
    MaxSdkCallbacks.OnRewardedAdReceivedRewardEvent += OnRewardedAdReceivedRewardEvent;

    // Load the first RewardedAd
    LoadRewardedAd();
}

private void LoadRewardedAd()
{
    MaxSdk.LoadRewardedAd( rewardedAdUnitId );
}

private void OnRewardedAdLoadedEvent(string adUnitId)
{
    // Rewarded ad is ready to be shown. MaxSdk.IsRewardedAdReady(rewardedAdUnitId) will now return 'true'

    // Reset retry attempt
    retryAttempt = 0;
}

private void OnRewardedAdFailedEvent(string adUnitId, int errorCode)
{
    // Rewarded ad failed to load 
    // We recommend retrying with exponentially higher delays up to a maximum delay (in this case 64 seconds)

    retryAttempt++;
    double retryDelay = Math.Pow(2, Math.Min(6, retryAttempt));
    
    Invoke("LoadRewardedAd", (float) retryDelay);
}

private void OnRewardedAdFailedToDisplayEvent(string adUnitId, int errorCode)
{
    // Rewarded ad failed to display. We recommend loading the next ad
    LoadRewardedAd();
}

private void OnRewardedAdDisplayedEvent(string adUnitId) {}

private void OnRewardedAdClickedEvent(string adUnitId) {}

private void OnRewardedAdDismissedEvent(string adUnitId)
{
    // Rewarded ad is hidden. Pre-load the next ad
    LoadRewardedAd();
}

private void OnRewardedAdReceivedRewardEvent(string adUnitId, MaxSdk.Reward reward)
{
    // Rewarded ad was displayed and user should receive the reward
}
```

## Showing a rewarded ad

To show a rewarded ad, call the following:

```cs
if (MaxSdk.IsRewardedAdReady(rewardedAdUnitId))
{
    MaxSdk.ShowRewardedAd(rewardedAdUnitId);
}
```