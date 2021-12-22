## App-ads.txtとは？
アプリパブリッシャーが広告主に対し広告リクエストの発信元であるアプリを所有していることを証明する方法です。
悪意のあるアプリが広告リクエストを偽造し不正取引を行う事を防ぐ目的で誕生しました。
App-ads.txtファイルを設置する事でDSP等のデマンドサイドがクロールし、正式なアプリからのリクエストなのかを判定します。
将来的にApp-ads.txtファイルが設定されてないアプリへの収益が減少する可能性があるため、
App-ads.txtファイルの設定をお願い致します。

## App-ads.txt設置方法
GooglePlayStor、AppStoreのアプリページの開発元URLとして登録されているWebサイトに設置頂きます。
サブドメインでなくルートドメイン直下に設置する必要があるため、
開発元URLがwww.example.comとして登録されている場合は、http://example.com/app-ads.txt に設置いただくか、
example.com/app-ads.txtからリダイレクトするように設定をお願い致します。

詳細はIABのマニュアルをご覧ください。
https://iabtechlab.com/wp-content/uploads/2019/03/app-ads.txt-v1.0-final-.pdf

以下、各ネットワークのApp-ads.txtファイルです。

## Applovin

```
applovin.com, 3db1879167f4973e0cd89f6a15315dd4, DIRECT
adcolony.com, 5d8cbf6671c93a42, RESELLER, 1ad675c9de6b5176
rubiconproject.com, 16356, RESELLER, 0bfd66d529a55807
openx.com, 540785403, RESELLER, 6a698e2ec38604c6
indexexchange.com, 191086, RESELLER
pubmatic.com, 158862, RESELLER, 5d62403b186f2ace
pubnative.net, 1007170, RESELLER, d641df8625486a7b
Verve.com, 15290, RESELLER, 0c8f5958fc2d6270
indexexchange.com, 191086, RESELLER
```

## Unity

```
adcolony.com, 801e49d1be83b5f9, RESELLER, 1ad675c9de6b5176
pokkt.com, 7606, RESELLER, c45702d9311e25fd
pubmatic.com, 159078, DIRECT, 5d62403b186f2ace
pubmatic.com, 159906, RESELLER, 5d62403b186f2ace
pubmatic.com, 158060, RESELLER, 5d62403b186f2ace
pubmatic.com, 160456, RESELLER, 5d62403b186f2ace
pubmatic.com, 160846, RESELLER, 5d62403b186f2ace
pubmatic.com, 156494, RESELLER, 5d62403b186f2ace
spotxchange.com, 85519, RESELLER, 7842df1d2fe2db34
spotx.tv, 85519, RESELLER, 7842df1d2fe2db34
openx.com, 540679900, RESELLER, 6a698e2ec38604c6
openx.com, 540838151, RESELLER, 6a698e2ec38604c6
openx.com, 541031350, RESELLER, 6a698e2ec38604c6
rubiconproject.com, 21526, RESELLER, 0bfd66d529a55807
rubiconproject.com, 20050, RESELLER, 0bfd66d529a55807
rubiconproject.com, 14334, RESELLER, 0bfd66d529a55807
reforge.in, 353, RESELLER
velismedia.com, 1137, RESELLER
appnexus.com, 2764, RESELLER
appnexus.com, 10617, RESELLER
appnexus.com, 9393, RESELLER
algorix.co, 54616, RESELLER
admixer.net, 4ca083cd-412f-49fe-b832-5b66ee490d9a, DIRECT
admixer.net, 4ca083cd-412f-49fe-b832-5b66ee490d9a, RESELLER
smartadserver.com, 3564, RESELLER
pubnative.net, 1006955, RESELLER, d641df8625486a7b
pubnative.net, 1007040, RESELLER, d641df8625486a7b
pubnative.net, 1006955, RESELLER, d641df8625486a7b
kidoz.net, 19692013, RESELLER
lemmatechnologies.com, 362, RESELLER, 7829010c5bebd1fb
lemmatechnologies.com, 552, RESELLER, 7829010c5bebd1fb
lemmatechnologies.com, 144, RESELLER, 7829010c5bebd1fb
webeyemob.com, 70097, RESELLER
appads.in, 106246, RESELLER
appads.in, 107606, RESELLER
indexexchange.com, 194080, RESELLER, 50b1c356f2c5c8fc
indexexchange.com, 194730, RESELLER, 50b1c356f2c5c8fc
indexexchange.com, 186684, RESELLER, 50b1c356f2c5c8fc
bidmachine.io, 113, RESELLER
rhythmone.com, 3630748062, RESELLER, a670c89d4a324e47
video.unrulymedia.com, 3630748062, RESELLER, a670c89d4a324e47
contextweb.com, 562499, RESELLER, 89ff185a4c4e857c
mobilefuse.com, 3847, RESELLER, 71e88b065d69c021
districtm.io, 102098, RESELLER, 3fd707be9c4527c3
districtm.io, 102058, RESELLER, 3fd707be9c4527c3
lunamedia.io, a49272ae78e0ed4beb713268644928f0, RESELLER, 524ecb396915caaf
e-planning.net, e1028cf4f3301b90, RESELLER, c1ba615865ed87b2
e-planning.net, ec771b05828a67fa, RESELLER, c1ba615865ed87b2
Se7en.es, 212432, RESELLER, 064bc410192443d8
prequel.tv, 513, RESELLER
decenterads.com, 191, RESELLER
inmobi.com, 61d733c3779d43e590c51c8bc078e10c, RESELLER, 83e75a7ae333ca9d
Improvedigital.com, 912, DIRECT
Improvedigital.com, 1887, RESELLER
aol.com, 57992, RESELLER, e1a5b5b6e3255540
Yahoo.com, 57992, RESELLER, e1a5b5b6e3255540
altitude-arena.com, FIRD0F0P6T2MLDMG7GCJFTBAI8, RESELLER
leanback.digital, ESS-D666, RESELLER, b1d30350acaf0176
Limpid.tv, 203722, RESELLER
smaato.com, 1100004890, RESELLER, 07bcf65f187117b4
smaato.com, 1100046578, RESELLER, 07bcf65f187117b4
ssp.logan.ai, LG12, RESELLER
admixer.co.kr, 1289, RESELLER
tpmn.io, 391, RESELLER
quantumdex.io, EXU5984, RESELLER
advertising.com, 25034, RESELLER
sonobi.com, 783272317b, RESELLER, d1a215d9eb5aee9e
beachfront.com, 13004, RESELLER, e2541279e8e2ca4d
adtarget.com.tr, 306742, DIRECT
admatic.com.tr, adm-pub-185375301865, DIRECT
adform.com, 2600, DIRECT
stroeer.com, 17938, DIRECT
google.com, pub-8871336478836087, RESELLER
google.com, pub-1684270488888206, RESELLER
```

## ironSource

```
ironsrc.com, 284419, Direct
admanmedia.com, 9, RESELLER
advertising.com, 8693, RESELLER
aol.com, 25910, RESELLER
appads.in, 105536, RESELLER
appnexus.com, 2480, RESELLER, f5ab79cb980f11d1
appnexus.com, 3368, RESELLER
appnexus.com, 7445, RESELLER
conversantmedia.com, 100234, RESELLER, 03113cd04947736d
google.com, pub-7452201096415972, RESELLER, f08c47fec0942fa0
improvedigital.com, 1114, RESELLER
improvedigital.com, 1532, RESELLER
indexexchange.com, 185996, RESELLER
inmobi.com, 3af76ebd8ed44d04b01d827c6f3bb5b4, RESELLER, 83e75a7ae333ca9d
loopme.com, 10287, RESELLER, 6c8d5f95897a5a3b
ninthdecimal.com, 6364d3f0f495b6ab9dcf8d3b5c6e0b01, RESELLER, 3aff2148687b274b
openx.com, 537153564, RESELLER, 6a698e2ec38604c6
openx.com, 539363588, RESELLER, 6a698e2ec38604c6
openx.com, 540298543, RESELLER, 6a698e2ec38604c6
openx.com, 540311484, RESELLER, 6a698e2ec38604c6
openx.com, 540421297, RESELLER, 6a698e2ec38604c6
pokkt.com, 5536, RESELLER, c45702d9311e25fd
pubmatic.com, 156177, RESELLER, 5d62403b186f2ace
pubmatic.com, 156372, RESELLER, 5d62403b186f2ace
pubmatic.com, 156425, RESELLER, 5d62403b186f2ace
pubmatic.com, 159087, RESELLER,5d62403b186f2ace
pubmatic.com, 160456, RESELLER, 5d62403b186f2ace
pubnative.net, 1007007, RESELLER, d641df8625486a7b
rhythmone.com, 3169196794, RESELLER, a670c89d4a324e47
rubiconproject.com, 11726, RESELLER, 0bfd66d529a55807
rubiconproject.com, 15526, RESELLER, 0bfd66d529a55807
rubiconproject.com, 16676, RESELLER, 0bfd66d529a55807
rubiconproject.com, 18364, RESELLER, 0bfd66d529a55807
rubiconproject.com, 20744, RESELLER, 0bfd66d529a55807
rubiconproject.com, 20942, RESELLER, 0bfd66d529a55807
smaato.com, 1100040398, RESELLER, 07bcf65f187117b4
smartadserver.com, 3020, RESELLER
smartclip.net, 411, RESELLER
Smartclip.net, 9394, RESELLER
smartstream.tv, 417, RESELLER
spotx.tv, 139784, RESELLER, 7842df1d2fe2db34
spotxchange.com, 139784, RESELLER, 7842df1d2fe2db34
spotxchange.com, 307720, RESELLER, 7842df1d2fe2db34
ssp.logan.ai, AJxF6R2a9M6CaTvK, RESELLER
stroeer.com, 17355, RESELLER
undertone.com, 3635, RESELLER
verve.com, 14561, RESELLER, 0c8f5958fc2d6270
video.unrulymedia.com, 3169196794, RESELLER
xad.com, 241, RESELLER, 81cbf0a75a5e0e9a
yieldlab.net, 2172218, RESELLER
smartclip.net, 8153, RESELLER
Pubnative.net, 1006856, RESELLER, d641df8625486a7b
rubiconproject.com, 22412, RESELLER, 0bfd66d529a55807
pubmatic.com, 160318, RESELLER, 5d62403b186f2ace
stroeer.com, 17379, RESELLER
```

## Pangle

```
pangleglobal.com, <7044>, DIRECT
```

## Ad Manager

```
google.com, pub-2067800044730756, RESELLER, f08c47fec0942fa0
```

## AdMob

AdMobのヘルプを確認ください。
https://support.google.com/admob/answer/9363762?hl=ja

## maio

```
i-mobile.co.jp, 〇〇〇〇, DIRECT
```

※〇〇〇〇の部分にmaioアカウントのパブリッシャーEIDを設定頂きます。
パブリッシャーEIDは営業担当に確認ください。