# Integration

## Download the latest SDK

**※ Gradleを利用せずに手動でSDKを導入したい場合は弊社営業にご連絡ください。**

### Gradle (Recommended)

**※ AppLovin MAXと共に配信するネットワークについては弊社担当営業よりご提案させていただきます。**

```groovy
// Repos
repositories {
    maven { url "https://artifact.bytedance.com/repository/pangle" }        // Pangleを利用しない場合は削除
    maven { url "https://imobile-maio.github.io/maven" }                    // maioを利用しない場合は削除
    maven { url "http://fan-adn.github.io/nendSDK-Android-lib/library" }    // nendを利用しない場合は削除
    maven { url "https://android-sdk.is.com" }                              // ironSourceを利用しない場合は削除
}

dependencies {
    implementation 'com.applovin:applovin-sdk:+'
    implementation 'com.applovin.mediation:bytedance-adapter:+'            // Pangleを利用しない場合は削除
    implementation 'com.applovin.mediation:google-adapter:+'               // AdMobを利用しない場合は削除
    implementation 'com.applovin.mediation:google-ad-manager-adapter:+'    // Ad Managerを利用しない場合は削除
    implementation 'com.applovin.mediation:maio-adapter:+'                 // maioを利用しない場合は削除
    implementation 'com.applovin.mediation:nend-adapter:+'                 // nendを利用しない場合は削除
    implementation 'com.applovin.mediation:unityads-adapter:+'             // Unity Adsを利用しない場合は削除
    implementation 'com.applovin.mediation:ironsource-adapter:+'           // ironSourceを利用しない場合は削除
}
```

To receive release updates, subscribe to our [GitHub repository](https://github.com/AppLovin/AppLovin-MAX-SDK-Android) .

### Add your Google AdMob App ID

**※ AdMobをご利用の場合は以下の設定を追加してください。**

In your app's `AndroidManifest.xml` , add a `<meta-data>` tag inside the `<application>` tag and replace `INSERT_YOUR_ADMOB_APP_ID_HERE` with your AdMob App ID.

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest ... >
    <application ... >
        <meta-data
            android:name="com.google.android.gms.ads.APPLICATION_ID"
            android:value="INSERT_YOUR_ADMOB_APP_ID_HERE"/>
        ...
    </application>
</manifest>
```

### Enable Google Ad Manager

**※ Ad Managerをご利用の場合は以下の設定を追加してください。**

In your app's `AndroidManifest.xml` , add a `<meta-data>` tag inside the `<application>` tag.

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest ... >
    <application ... >
        <meta-data
              android:name="com.google.android.gms.ads.AD_MANAGER_APP"
              android:value="true"/>
        ...
    </application>
</manifest>
```

## Add your AppLovin SDK Key

Add the following line into your AndroidManifest.xml. This needs to go inside the application tag:

```
<meta-data android:name="applovin.sdk.key" android:value="※SDK keyを入力してください"/>
```

**※ SDK keyにつきましては弊社営業からご連絡いたします。**

## Initialize the SDK

Initialize the SDK as soon as possible after your app starts by calling the `initializeSdk()` method and passing in an Activity context. A good place to initialize would be the `onCreate()` method of your launch Activity.

```java
// Java

public class MainActivity extends Activity
{
    protected void onCreate(Bundle savedInstanceState)
    {
        AppLovinSdk.getInstance( this ).setMediationProvider( "max" );
        AppLovinSdk.initializeSdk( this, new AppLovinSdk.SdkInitializationListener() {
            @Override
            public void onSdkInitialized(final AppLovinSdkConfiguration configuration)
            {
                // AppLovin SDK is initialized, start loading ads
            }
        } );
    }
}
```

```kotlin
// Kotlin

class MainActivity : Activity()
{
    override fun onCreate(savedInstanceState: Bundle?)
    {
        AppLovinSdk.getInstance( this ).setMediationProvider( "max" )
        AppLovinSdk.getInstance( this ).initializeSdk({ configuration: AppLovinSdkConfiguration ->
            // AppLovin SDK is initialized, start loading ads
        })
    }
}
```