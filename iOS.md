# AdMobメディエーション導入マニュアル(iOS)

※本ドキュメントはアイモバイルにAdMobの運用/管理を任せる場合のマニュアルになります。
ご自身で運用/管理される場合は [Integrating i-mobile with Mediation](https://developers.google.com/admob/ios/mediation/imobile) を参照してください。

## 広告SDK導入

AdMobの広告を表示するためには、Googleの広告SDKを導入する必要があります。
下記リンク先の手順にしたがってSDKを導入してください。

- [スタートガイド(英語)](https://developers.google.com/admob/ios/quick-start)

## 各ネットワークのSDK・アダプター導入

利用するネットワークに応じたSDK・アダプターを導入する必要があります。
下記リンク先の手順にしたがってSDK・アダプターを導入してください。
ご利用頂くネットワークについては弊社営業担当からご提案させて頂きます。
AdMob管理画面のメディエーションの設定は弊社側で行います。

- [i-mobile(英語)](https://developers.google.com/admob/ios/mediation/imobile#step_3_import_the_i-mobile_sdk_and_adapter)
- [maio(英語)](https://developers.google.com/admob/ios/mediation/maio#step_3_import_the_maio_sdk_and_adapter)
- [Unity Ads(英語)](https://developers.google.com/admob/ios/mediation/unity#step_3_import_the_unity_ads_sdk_and_adapter)
- [AppLovin(英語)](https://developers.google.com/admob/ios/mediation/applovin#step_3_import_the_applovin_sdk_and_adapter)
- [nend(英語)](https://developers.google.com/admob/ios/mediation/nend#step_3_import_the_nend_sdk_and_adapter)
- [Amazon(英語)](https://github.com/imobile/app-mediation/wiki/Amazon_iOS) **（※SDK、アダプタの導入だけでなく、プログラムの実装が必要になります）**

## 実装

下記リンク先の手順にしたがって広告表示の処理を実装してください。

### バナー広告

- [実装手順(英語)](https://developers.google.com/admob/ios/banner)
- [サンプル(Swift)](https://github.com/googleads/googleads-mobile-ios-examples/tree/master/Swift/admob/BannerExample)
- [サンプル(Objective-C)](https://github.com/googleads/googleads-mobile-ios-examples/tree/master/Objective-C/admob/BannerExample)

### インタースティシャル広告

- [実装手順(英語)](https://developers.google.com/admob/ios/interstitial)
- [サンプル(Swift)](https://github.com/googleads/googleads-mobile-ios-examples/tree/master/Swift/admob/InterstitialExample)
- [サンプル(Objective-C)](https://github.com/googleads/googleads-mobile-ios-examples/tree/master/Objective-C/admob/InterstitialExample)

### ネイティブ広告

- [実装手順(英語)](https://developers.google.com/admob/ios/native/start)
- [サンプル(Swift)](https://github.com/googleads/googleads-mobile-ios-examples/tree/master/Swift/admob/NativeAdvancedExample)
- [サンプル(Objective-C)](https://github.com/googleads/googleads-mobile-ios-examples/tree/master/Objective-C/admob/NativeAdvancedExample)

### 動画リワード広告

- [実装手順(英語)](https://developers.google.com/admob/ios/rewarded-video)
- [サンプル(Swift)](https://github.com/googleads/googleads-mobile-ios-examples/tree/master/Swift/admob/RewardedVideoExample)
- [サンプル(Objective-C)](https://github.com/googleads/googleads-mobile-ios-examples/tree/master/Objective-C/admob/RewardedVideoExample)

## Ad Manager(Adx)からの移行時の注意

AdMobとAd Manager(Adx)の実装方法には一部で違いがあります。
お問い合わせの多い点についてまとめましたので、Ad Managerから移行される方はご注意ください。

### AdMobには個々のアプリにIDが存在する

Ad Managerでは `Info.plist` に [Ad Managerであることを示す固定値を記載する](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/quick-start#update_your_infoplist) 必要がありました。
AdMobでは同じ領域に [アプリIDを記載する](https://developers.google.com/admob/ios/quick-start#update_your_infoplist) 必要があります。
Ad Managerのような固定値ではなく、アプリごとに異なる値になりますのでご注意ください。

### AdMobではSDKの初期化処理が必要になる

AdMobでは広告表示の前に `startWithCompletionHandler:` メソッドを呼び出して、 [SDKを初期化する](https://developers.google.com/admob/ios/quick-start#initialize_mobile_ads) 必要があります。
