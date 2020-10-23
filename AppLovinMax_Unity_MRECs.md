# MRECs

## Creating a MREC

To load a MREC, call the following using your ad unit and desired adview position:

```cs
string mrecAdUnitId = "YOUR_MREC_AD_UNIT_ID"; // Retrieve the id from your account

public void InitializeMRecAds()
{
    // MRECs are sized to 300x250 on phones and tablets
    MaxSdk.CreateMRec(mrecAdUnitId, MaxSdkBase.AdViewPosition.Centered);
}
```

## Displaying a MREC

To show a MREC ad, call the following:

```cs
MaxSdk.ShowMRec(mrecAdUnitId);
```

To hide a MREC ad, call the following:

```cs
MaxSdk.HideMRec(mrecAdUnitId);
```