# AdMobメディエーション導入マニュアル(Android)

※本ドキュメントはアイモバイルにAdMobの運用/管理を任せる場合のマニュアルになります。
ご自身で運用/管理される場合は [Integrating i-mobile with Mediation](https://developers.google.com/admob/android/mediation/imobile) を参照してください。

## 広告SDK導入

AdMobの広告を表示するためには、Googleの広告SDKを導入する必要があります。
下記リンク先の手順にしたがってSDKを導入してください。

- [スタートガイド(英語)](https://developers.google.com/admob/android/quick-start)

## 各ネットワークのSDK・アダプター導入

利用するネットワークに応じたSDK・アダプターを導入する必要があります。
下記リンク先の手順にしたがってSDK・アダプターを導入してください。
ご利用頂くネットワークについては弊社営業担当からご提案させて頂きます。
AdMob管理画面のメディエーションの設定は弊社側で行います。

- [i-mobile](https://developers.google.com/admob/android/mediation/imobile?hl=en#step_3_import_the_i-mobile_sdk_and_adapter)
- [maio](https://developers.google.com/admob/android/mediation/maio?hl=en#step_3_import_the_maio_sdk_and_adapter)
- [Unity Ads](https://developers.google.com/admob/android/mediation/unity?hl=en#step_3_import_the_unity_ads_sdk_and_adapter)
- [AppLovin](https://developers.google.com/admob/android/mediation/applovin?hl=en#step_3_import_the_applovin_sdk_and_adapter)
- [ironSource](https://developers.google.com/admob/android/mediation/ironsource?hl=en#step_3_import_the_ironsource_sdk_and_adapter)
- [Amazon](https://github.com/imobile/app-mediation/wiki/Amazon_Android) **（※SDK、アダプタの導入だけでなく、プログラムの実装が必要になります）**
- [InMobi](https://developers.google.com/admob/android/mediation/inmobi?hl=en#step_3_import_the_inmobi_sdk_and_adapter)
- [Pangle](https://developers.google.com/admob/android/mediation/pangle?hl=en#step_3_import_the_pangle_sdk_and_adapter)
- [Moloco](https://developers.google.com/admob/android/mediation/moloco?hl=ja#step_3)
- [Liftoff](https://developers.google.com/admob/android/mediation/liftoff-monetize?hl=ja#step_3)
- [Mintegral](https://developers.google.com/admob/android/mediation/mintegral?hl=ja#step_3_import_the_mintegral_sdk_and_adapter)
- [LINE](https://developers.google.com/admob/android/mediation/line?hl=ja#step_3_import_the_line_ads_network_sdk_and_adapter)
- [DT Exchange](https://developers.google.com/admob/android/mediation/dt-exchange?hl=ja#step_3_import_the_dt_sdk_and_adapter)

## 実装

下記リンク先の手順にしたがって広告表示の処理を実装してください。

### バナー広告

- [実装手順](https://developers.google.com/admob/android/banner)
- [サンプル(Java)](https://github.com/googleads/googleads-mobile-android-examples/tree/master/java/admob/BannerExample)
- [サンプル(Kotlin)](https://github.com/googleads/googleads-mobile-android-examples/tree/master/kotlin/admob/BannerExample)

### インタースティシャル広告

- [実装手順](https://developers.google.com/admob/android/interstitial)
- [サンプル(Java)](https://github.com/googleads/googleads-mobile-android-examples/tree/master/java/admob/InterstitialExample)
- [サンプル(Kotlin)](https://github.com/googleads/googleads-mobile-android-examples/tree/master/kotlin/admob/InterstitialExample)

### ネイティブ広告

- [実装手順](https://developers.google.com/admob/android/native/start)
- [サンプル(Java)](https://github.com/googleads/googleads-mobile-android-examples/tree/master/java/admob/NativeAdvancedExample)
- [サンプル(Kotlin)](https://github.com/googleads/googleads-mobile-android-examples/tree/master/kotlin/admob/NativeAdvancedExample)

### 動画リワード広告

- [実装手順](https://developers.google.com/admob/android/rewarded-video)
- [サンプル(Java)](https://github.com/googleads/googleads-mobile-android-examples/tree/master/java/admob/RewardedVideoExample)
- [サンプル(Kotlin)](https://github.com/googleads/googleads-mobile-android-examples/tree/master/kotlin/admob/RewardedVideoExample)

## SDK収集データ一覧

- [SDK収集データ一覧](https://github.com/imobile/app-mediation/wiki/Android_CollectedData)
