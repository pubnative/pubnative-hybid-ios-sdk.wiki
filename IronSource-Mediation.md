To use **HyBid SDK** directly in IronSource Mediation you will need to integrate the IronSource SDK and the Hybid SDK into your app.

## Integrate IronSource SDK

To integrate IronSource SDK into your app you should follow the instructions in their [website](https://developers.is.com/ironsource-mobile/ios/ios-sdk/).

## Integrate HyBid SDK

To integrate the HyBid SDK follow the instruction in the [integration](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid) page.

## Integrate The IronSource Adapters
There are 2 ways that you can install HyBid into your application;

### 1. Drag & Drop Adapter Files

To use the IronSource Adapters in your project, head over to [IronSource HyBid Adapters](https://github.com/pubnative/ironSource-hybid-adapters-ios) repository and import all the adapter files to your project.

### Swift Integration

To use the IronSource Adapters in your Swift project, ensure that you have a Bridging Header file in your project and the Objective-C Bridging Header build setting under Swift Compiler - Code Generation has a path to the header

### 2. Cocoapods

* If you're using [CocoaPods](https://cocoapods.org), you can add the adapters to your project using `Podfile`. Check the listed repository for a detailed integration guide for [IronSource](https://github.com/pubnative/ironSource-hybid-adapters-ios) adapters.

## Demo App
You can find a demo app with code samples for this type of integration [here](https://github.com/pubnative/hybid-ios-ironSource-mediation-demo).

## Set up the placements on IronSource Dashboard

To set up the HyBid Adapters in the IronSource mediation you need to follow a few steps. 

If you already have an app and ad units created then you can skip these steps.

### Create an App

Create a new app in the IronSource Dashboard

![](https://github.com/pubnative/pubnative-hybid-ios-sdk-private/blob/development/wiki-images/IronSource-Mediation-Image-1.png)

If your app is published you can look it up using the URL from the App Store.

![](https://github.com/pubnative/pubnative-hybid-ios-sdk-private/blob/development/wiki-images/IronSource-Mediation-Image-2.png)

Otherwise, just enter the basic information on the dialog.

![](https://github.com/pubnative/pubnative-hybid-ios-sdk-private/blob/development/wiki-images/IronSource-Mediation-Image-3.png)

Enable all the formats you want to integrate into your app. Use the **``APP KEY``** you are given to initialize the IronSource SDK as specified in the documentation.

![](https://github.com/pubnative/pubnative-hybid-ios-sdk-private/blob/development/wiki-images/IronSource-Mediation-Image-4.png)

### Setup Verve mediation network

Select the **SDK Networks** tab on the side menu.

![](https://github.com/pubnative/pubnative-hybid-ios-sdk-private/blob/development/wiki-images/IronSource-Mediation-Image-5.png)

Select the **Manage Networks** option.

![](https://github.com/pubnative/pubnative-hybid-ios-sdk-private/blob/development/wiki-images/IronSource-Mediation-Image-6.png)

Click on the **Custom Adapter** button to search for Verve as a network.

![](https://github.com/pubnative/pubnative-hybid-ios-sdk-private/blob/development/wiki-images/IronSource-Mediation-Image-7.png)

Input the Verve network key: **15ba9be25**

![](https://github.com/pubnative/pubnative-hybid-ios-sdk-private/blob/development/wiki-images/IronSource-Mediation-Image-8.png)

Once Verve appears as one of the mediation networks configured for your app, use the zone ids you received from your account manager to set up the adapters for each format. You can set up more than one adapter per format.

![](https://github.com/pubnative/pubnative-hybid-ios-sdk-private/blob/development/wiki-images/IronSource-Mediation-Image-9.png)

![](https://github.com/pubnative/pubnative-hybid-ios-sdk-private/blob/development/wiki-images/IronSource-Mediation-Image-10.png)

## Setup placements with Verve network

Navigate to the **Ad Units & Placements** section on the dashboard.

Create your placements for each format

![](https://github.com/pubnative/pubnative-hybid-ios-sdk-private/blob/development/wiki-images/IronSource-Mediation-Image-11.png)

After creating your placements, you can use the names to request ads.

## Request Ads

Ads should be requested using the regular IronSource process using the generated **Placement name**. You can find the instructions in the IronSource [developers page](https://developers.is.com/ironsource-mobile/ios/interstitial-integration-ios/).
