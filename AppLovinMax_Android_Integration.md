# Integration

## Download the latest SDK

**※ Gradleを利用せずに手動でSDKを導入したい場合は弊社営業にご連絡ください。**

### Gradle (Recommended)

**※ AppLovin MAXと共に配信するネットワークについては弊社担当営業よりご提案させていただきます。**

```groovy
// Repos
repositories {
    maven { url "https://imobile-maio.github.io/maven" }                    // maioを利用しない場合は削除
    maven { url "http://fan-adn.github.io/nendSDK-Android-lib/library" }    // nendを利用しない場合は削除
    maven { url "https://applovin.bintray.com/Android-Adapter-SDKs" }
}

dependencies {
    implementation 'com.applovin:applovin-sdk:+'
    implementation 'com.applovin.mediation:bytedance-adapter:+'    // Pangleを利用しない場合は削除
    implementation 'com.applovin.mediation:google-adapter:+'       // AdMobを利用しない場合は削除
    implementation 'com.applovin.mediation:maio-adapter:+'         // maioを利用しない場合は削除
    implementation 'com.applovin.mediation:nend-adapter:+'         // nendを利用しない場合は削除
    implementation 'com.applovin.mediation:unityads-adapter:+'     // Unity Adsを利用しない場合は削除
}
```

To receive release updates, subscribe to our [GitHub repository](https://github.com/AppLovin/AppLovin-MAX-SDK-Android) .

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