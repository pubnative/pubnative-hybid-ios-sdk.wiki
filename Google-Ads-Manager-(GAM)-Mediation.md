To use **HyBid SDK** directly in Google Ads Manager Mediation you will need to integrate the Google Ads SDK and the HyBid SDK into your app.

## Integrate Google Ads Manager SDK

To integrate Google Ads Manager SDK into your app you should follow the instructions in their [website](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/quick-start).

## Integrate HyBid SDK

To integrate the HyBid SDK follow the instruction in the [integration](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid) page.

## Integrate The GAD (AdMob) Adapter

There are 2 ways that you can install HyBid into your application;

### 1. Drag & Drop Adapter Files

To use the GAD (AdMob) Adapter in your project, head over to [Google Mobile Ads HyBid Adapters](https://github.com/pubnative/googleMobileAds-hybid-adapters-ios) repository and import all the adapter files to your project.

### Swift Integration

To use the GAD (AdMob) Adapter in your Swift project, ensure that you have a Bridging Header file in your project and the Objective-C Bridging Header build setting under Swift Compiler - Code Generation has a path to the header

### 2. Cocoapods

* If you're using [CocoaPods](https://cocoapods.org), you can add the adapters to your project using `Podfile`. Check the listed repository for a detailed integration guide for [Google Mobile Ads HyBid](https://github.com/pubnative/googleMobileAds-hybid-adapters-ios) adapters.

## Create a New Mobile App

In the **Inventory** section, create a new mobile app that you would like to monetize:

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/gam_mediation_1.png)

Share App ID for this app with your mobile developer. _(It would be in the format **`ca-app-pub-...~....`**)_

## Create a New Ad Unit

In the **Inventory** section, create ad unit with relevant size:

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/gam_mediation_2.png)

Supported sizes are:
* 320x50
* 300x250
* 320x480

## Create a New Mobile Application Tag

In the **Ad unit** section, create Mobile application tag:

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/gam_mediation_3.png)

Share the **tag** details with your mobile developer. _(It would be in the format **`/219576711/iOS_320x50_mediation`**)_

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/gam_mediation_4.png)

## Create a New Company and New Ad Network

In the **Delivery** section, go to **Yield Groups** and create a new yield group.

For this step, you would need to create first: New Ad network _(e.g. can be called V-test-adnetwork)_

At this step you might need to create a new company. You can create Ad Network -> Choose Other Company -> Enable Mediation:

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/gam_mediation_5.png)

## Create a New Yield Group

Add a **new yield partner**:

Choose:
* **Yield Partner:** **Network** from previous step
* **Integration type:** Custom Event
* **Status:** **Active**
* **Default CPM:** Setup **CPM** to match waterfall position
* **Override dynamic CPM:** ✅
* **Label:** Add a name for reporting
* **Class Name:** **`HyBidGADBannerCustomEvent`** _(Please refer to the mapping table below)_
* **Parameter:** Should be obtained from **account manager** (e.g. 
``` Json
{"pn_app_token": "3e98d63843d8437c8d35a05edab557dd", "pn_zone_id": "1"}
```

### Custom Events

**For Google Mobile Ads SDK Pre `v:8.0.0`;**

* **Custom event for Tablet Banner (Leaderboard):** `HyBidAdMobMediationLeaderboardCustomEvent`
* **Custom event for Banner:** `HyBidAdMobMediationBannerCustomEvent`
* **Custom event for MRect:** `HyBidAdMobMediationMRectCustomEvent`
* **Custom event for Interstitial:** `HyBidAdMobMediationInterstitialCustomEvent`
* **Custom event for Rewarded:** `HyBidAdMobMediationRewardedCustomEvent`

**For Google Mobile Ads SDK `v:8.0.0` and above;**

* **Custom event for Tablet Banner (Leaderboard):** `HyBidGADLeaderboardCustomEvent`
* **Custom event for Banner:** `HyBidGADBannerCustomEvent`
* **Custom event for MRect:** `HyBidGADMRectCustomEvent`
* **Custom event for Interstitial:** `HyBidGADInterstitialCustomEvent`
* **Custom event for Rewarded:** `HyBidGADRewardedCustomEvent`

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/gam_mediation_6.png)

Create a **new yield group** and target the mobile app and inventory size:

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/gam_mediation_7.png)

Save **yield group**:

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/gam_mediation_8.png)