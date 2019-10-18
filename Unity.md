# AdMobメディエーション導入マニュアル(Unity)

※本ドキュメントはアイモバイルにAdMobの運用/管理を任せる場合のマニュアルになります。
ご自身で運用/管理される場合は [Integrating i-mobile with Mediation](https://developers.google.com/admob/unity/mediation/imobile) を参照してください。

## 広告SDK導入

AdMobの広告を表示するためには、Googleの広告SDKを導入する必要があります。
下記リンク先の手順にしたがってSDKを導入してください。

- [スタートガイド](https://developers.google.com/admob/unity/start)

## 各ネットワークのSDK・アダプター導入

利用するネットワークに応じたSDK・アダプターを導入する必要があります。
下記リンク先の手順にしたがってSDK・アダプターを導入してください。
ご利用頂くネットワークについては弊社営業担当からご提案させて頂きます。
AdMob管理画面のメディエーションの設定は弊社側で行います。

- i-mobile
    - [Android](https://github.com/imobile/imp-issue/blob/master/assets/%2328/android.md#%E5%90%84%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%AEsdk%E3%82%A2%E3%83%80%E3%83%97%E3%82%BF%E3%83%BC%E5%B0%8E%E5%85%A5) および [iOS](https://github.com/imobile/imp-issue/blob/master/assets/%2328/ios.md#%E5%90%84%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%AEsdk%E3%82%A2%E3%83%80%E3%83%97%E3%82%BF%E3%83%BC%E5%B0%8E%E5%85%A5) の手順を参照してください。
- [maio(英語)](https://developers.google.com/admob/unity/mediation/maio#step_3_import_the_maio_sdk_and_adapter)
- [Unity Ads(英語)](https://developers.google.com/admob/unity/mediation/unity#step_3_import_the_unity_sdk_and_adapter)
- [AppLovin(英語)](https://developers.google.com/admob/unity/mediation/applovin#import)

## 実装

下記リンク先の手順にしたがって広告表示の処理を実装してください。

### バナー広告

- [実装手順](https://developers.google.com/admob/unity/banner)

### インタースティシャル広告

- [実装手順](https://developers.google.com/admob/unity/interstitial)

### ネイティブ広告

- [実装手順](https://developers.google.com/admob/unity/native-advanced-unified)

### 動画リワード広告

- [実装手順](https://developers.google.com/admob/unity/rewarded-video)

## Ad Manager(Adx)からの移行時の注意

AdMobとAd Manager(Adx)の設定方法には一部で違いがあります。
詳細はドキュメントの [AdMobアプリIDを設定する](https://developers.google.com/admob/unity/start?hl=ja#set_your_admob_app_id) を参照してください。 
