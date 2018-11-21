## SDKバージョンの確認

広告が表示されない等の問題が発生した場合、SDKのバージョンをご確認ください。

## 最新バージョンのリンク
現在の最新バージョンは以下のURLからご確認ください。<br>
[https://github.com/geniee-ssp/Geniee-Android-SDK/tree/master#latest-sdk-version](https://github.com/geniee-ssp/Geniee-Android-SDK/tree/master#latest-sdk-version)


## バージョンの確認方法
### Mavenを使用している場合
Mavenを使用している場合は、`Module>build.gradle`に記載しているバージョンを確認してください。

```
dependencies {  
    // Geniee
    implementation 'jp.co.geniee.gnadsdk:GNAdSDK:3.3.0' // GenieeSDK
    implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter:2.3.1'
    implementation 'jp.co.geniee.gnaddfprewardmediationadapter:GNAdDFPRewardMediationAdapter:3.3.0.0'
}
```

### ライブラリを手動導入している場合
ライブラリを手動導入している場合は、ライブラリを配置しているフォルダ(`app>libs`等)を確認して、jar,aarファイルに記載されているバージョンを確認してください。

## DFP Adapterのバージョンルール
GNAdSDK:3.3.0よりDFP Adapterのバージョンルールは`<GNAdSDK SDK version>.<adapter patch version>`となります。そのため、GNAdSDKのバージョンが上がる場合はそのSDKで動作検証が完了したDFP Adapterが作成されます。また、DFP Adapterの修正がある場合はadapter patch versionが上がります。<br>
例えばGNAdSDK:3.3.0であれば、GNAdDFPBannerMediationAdapterのバージョンは3.3.0.0となりますが、DFP Adapterの修正がある場合は3.3.0.1となります。

