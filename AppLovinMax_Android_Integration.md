# Integration

## Download the latest SDK

**※ Gradleを利用せずに手動でSDKを導入したい場合は弊社営業にご連絡ください。**

### Gradle (Recommended)

```groovy
dependencies {
    implementation 'com.applovin:applovin-sdk:+'
    ...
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