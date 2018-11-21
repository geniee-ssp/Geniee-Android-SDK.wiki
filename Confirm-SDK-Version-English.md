## Checking the SDK version

If you encounter problems such as advertisement not being displayed, please check the SDK version.

## Latest version link
Please check the current latest version from the following URL. <br>
[https://github.com/geniee-ssp/Geniee-Android-SDK/tree/master#latest-sdk-version](https://github.com/geniee-ssp/Geniee-Android-SDK/tree/master#latest-sdk-version)

## How to check the version
### When using Maven
If you are using Maven, please check the version listed in `Module>build.gradle`.

```
dependencies {  
    // Geniee
    implementation 'jp.co.geniee.gnadsdk:GNAdSDK:3.3.0' // GenieeSDK
    implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter:2.3.1'
    implementation 'jp.co.geniee.gnaddfprewardmediationadapter:GNAdDFPRewardMediationAdapter:3.3.0.0'
}
```

### When library is installed manually
If you are installing the library manually, check the folder where the library is located (eg `app> libs`) and check the version listed in jar, aar file.

## DFP Adapter version rule
GNAdSDK: Since version 3.3.0, the version rule of DFP Adapter is `<GNAdSDK SDK version>. <Adapter patch version>`.
Therefore, if the version of GNAdSDK goes up, a DFP Adapter linked to the latest SDK will be created. Also, if there is a fix for DFP Adapter, adapter patch version will go up. <br>
For example, if GNAdSDK: 3.3.0, the version of GNAdDFPBannerMediationAdapter will be 3.3.0.0, but if there is a fix for DFP Adapter it will be 3.3.0.1.

