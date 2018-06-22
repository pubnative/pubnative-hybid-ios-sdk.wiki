To use **PubNativeLite SDK** directly in MoPub Mediation you will need to integrate the MoPub SDK and the PubNativeLite SDK into your app.

Please note that the adapters currently only support standard formats (Banner, Medium, Interstitial). No native support has been added yet.

## Integrate MoPub SDK

[Download](https://github.com/mopub/mopub-ios-sdk) and install the MoPub iOS SDK as described in the [MoPub Wiki](https://github.com/mopub/mopub-ios-sdk/wiki#download-the-mopub-ios-sdk).

## Integrate PubNativeLite SDK

To integrate the PubNativeLite SDK follow the instruction in the [integration](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/Setup-PubNative-Lite) page.

## Integrate The MoPub Adapter

To use the MoPub Adapter in your project, simply import **`PubnativeLite/PubnativeLiteDemo/Adapters/MoPubAdapter/Mediation`** file and all of its contents to your project.

### Swift Integration

To use the MoPub Adapter in your Swift project, ensure that you've imported **`PubnativeLite/PubnativeLiteDemo/Adapters/PNLite-Bridging-Header.h`** to your project and the Objective-C Bridging Header build setting under Swift Compiler - Code Generation has a path to the header

## Set Up Network on MoPub Dashboard

To set up the PubNativeLite Adapters in the MoPub mediation you need to follow a few steps. 

If you already have an app and ad units created then you can skip those parts.

### Create an App

![](https://github.com/pubnative/pubnative-lite-ios-sdk/blob/development/wiki-images/MoPub-Mediation-Image-1.png)