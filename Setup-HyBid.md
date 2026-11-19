## Migration from older versions to the HyBid SDK v: 2.21.0

As you might have noticed, there are some breaking changes and deprecations that are introduced with v: 2.21.0. What that means is that if your project uses the older version of the HyBid SDK, we encourage you to check out the **Migration to HyBid iOS SDK v: 2.21.0** document [here](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Migration-to-HyBid-SDK-v:-2.21.0) for a smoother migration.

## Install HyBid SDK

There are 2 ways that you can install HyBid into your application;

### 1. Cocoapods

* If you're using [CocoaPods](https://cocoapods.org), you can add the following line to your `Podfile`. **This will get you the full featured HyBid iOS SDK.**

```ruby
pod 'HyBid', '3.10.0'
```

* However, if you want a specific feature / some features from the HyBid iOS SDK, now you can get them by installing the desired module(s). Down below you'll find a list to the available modules. You can install as little as one module, or multiple modules based on your application's need by adding them to your `Podfile`.

**For Banner Ads** 
```ruby
pod `HyBid/Banner`, '3.10.0'
```
**For Fullscreen / Interstitial Ads**
```ruby
pod `HyBid/FullScreen`, '3.10.0'
```
**For Rewarded Video Ads** 
```ruby
pod `HyBid/RewardedVideo`, '3.10.0'
```
**For Native Ads** 
```ruby
pod `HyBid/Native`, '3.10.0'
```

### 2. Install via Swift Package Manager (SPM)`

You can use **Swift Package Manager** to integrate HyBid directly into your Xcode project  
(supported from **HyBid v3.7.1+**).

### Add the HyBid SPM package

1. In Xcode, open your project and go to:

   **File → Add Packages…**

2. Enter the HyBid SPM repository URL:

`https://github.com/vervegroup/hybid-ios-spm-sdk`

3. Set the **Dependency Rule** to:

**Up to Next Major Version**

and use:

`3.10.0 < 4.0.0`

*(or the latest available version)*

4. When **“Choose Package Products for HyBid”** appears, select **HyBid** and click **Add Package**.

The HyBid SDK will now appear under **Package Dependencies** in your project.

### Requirements

- Xcode 15+ (Swift Package Manager with Swift 5.9+)
- iOS 12+

### 3. Drag & Drop `HyBid.xcframework`

* [Download](https://github.com/pubnative/pubnative-hybid-ios-sdk/releases) `HyBid.xcframework` and simply drag and drop the `HyBid.xcframework` file and the content of `OMSDK_Pubnativenet` folder into your project's target.

**IMPORTANT NOTES:**
1. Make sure for both `HyBid.xcframework` and `OMSDK_Pubnativenet.xcframework` are set for **Embed & Sign** in General, under "Frameworks, Libraries and Embedded Content".
2. If you face an error similar to:
```
Missing path from XCFramework 'HyBid.xcframework' as defined by 'DebugSymbolsPath' in its Info.plist file
```
make sure to remove/comment out the `*.dSYM` line from your project's `.gitignore` file.

**NOTE:** _If you already have the previous versions of HyBid iOS SDK in your project and you are updating to the `HyBid.xcframework`, you need to remove the **Run Script** under **Build Phases**. You don't need that anymore._

**NOTE:** Make sure you add the following to your app's `info.plist`:
```ruby
<key>NSLocationWhenInUseUsageDescription</key>
<string>A simple text that describes why your app needs the location</string>
```

## Integrate The Adapters

There are 2 ways that you can install Adapters into your application;

### 1. Drag & Drop Adapter Files

To use the Adapters in your project, head over to either [MoPub HyBid Adapters](https://github.com/pubnative/mopub-hybid-adapters-ios) and/or [Google Mobile Ads HyBid Adapters](https://github.com/pubnative/googleMobileAds-hybid-adapters-ios) repository and import all the adapter files to your project.

### Swift Integration

To use the Adapters in your Swift project, ensure that you have a Bridging Header file in your project and the Objective-C Bridging Header build setting under Swift Compiler - Code Generation has a path to the header

### 2. Cocoapods

* If you're using [CocoaPods](https://cocoapods.org), you can add the adapters to your project using `Podfile`. Check the listed repositories for a detailed integration guide for [MoPub HyBid](https://github.com/pubnative/mopub-hybid-adapters-ios) and [Google Mobile Ads HyBid](https://github.com/pubnative/googleMobileAds-hybid-adapters-ios) adapters.

## SKAdNetwork Support

**`SKAdNetwork`** is an attribution solution introduced by Apple. It validates advertiser-driven app installations without disclosing user-level data. Starting with the iOS 14, the utilization of **`SKAdNetwork`** framework will become more important since IDFA (Apple’s Identifier for Advertiser) is going to be opted-out by default.

To comply with `SKAdNetwork` standards, 

1. Control-click or Right-click a property list (`Info.plist`) in the Project navigator, then choose Open As > Source Code from the pop-up menu
2. Add a **`SKAdNetworkItems`** key with **`SKAdNetworkIdentifier`** values to your `Info.plist`, by using [this code](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/SKAdNetwork-IDs).


## Initialise SDK

Add the **`HyBid.framework`** to your code.

**Swift:**
```swift
import HyBid
```

**Objective-C:**
```objective-c
#import <HyBid/HyBid.h>
#if __has_include(<HyBid/HyBid-Swift.h>)
    #import <HyBid/HyBid-Swift.h>
#else
    #import "HyBid-Swift.h"
#endif
```

Before making any requests, you must initialise HyBid iOS SDK by calling **`init()`** method **and wait for its completion.** Ideally, you should call this **`init()`** method in your app's AppDelegate.

**Swift:**
```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
//...
//....
    HyBid.initWithAppToken("<YOUR_APP_TOKEN_HERE>", completion: nil)
//...
//....      
    return true
}
```

**Objective-C:**
```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
//...
//....
    [HyBid initWithAppToken:@"<YOUR_APP_TOKEN_HERE>" completion:nil];
//...
//....
    return YES;
}
```

## Advanced Configurations

There are certain parameters that should be configured in the SDK before doing any type of interaction with it. Ensure to configure these parameters only 1 per session.

### COPPA compliance

If your app is intended for children you should set [COPPA](https://en.wikipedia.org/wiki/Children%27s_Online_Privacy_Protection_Act) as `true` in order to protect the privacy of the information in their devices. It is disabled by default.

**Swift:**
```swift
HyBid.setCoppa(Bool)
```

**Objective-C:**
```objective-c
[HyBid setCoppa:BOOL];
```

### Test Mode

In development, you should set Test Mode as **`true`** for our SDK and disable it in the release. It allows not to track impressions and tracks on the server side of development application:

**Swift:**
```swift
HyBid.setTestMode(Bool)
```

**Objective-C:**
```objective-c
[HyBid setTestMode:BOOL];
```

### Location tracking

If the user has given location permissions, HyBid SDK will use the available user location to provide better targeted ads. 
This feature is enabled by default, but can be disabled by setting the **HyBid.setLocationTracking** on the HyBid class:

**Swift:**
```swift
HyBid.setLocationTracking(Bool)
```

**Objective-C:**
```objective-c
[HyBid setLocationTracking:BOOL];
```

### Location updates

The SDK refreshes the user location after every ad request if the user has given permission for location tracking. This is done to keep the best accuracy possible. However if the app will do many requests in a short time it might display location updates very often which can be intrusive for some users. 

You can disable this behaviour by setting the **setLocationUpdatesEnabled** on the HyBid class:

**Swift:**
```swift
HyBid.setLocationUpdates(Bool)
```

**Objective-C:**
```objective-c
[HyBid setLocationUpdates:BOOL];
```

Keep in mind that if location tracking is disabled, anything you set in here will have no effect since location tracking will be disabled globally for HyBid SDK


### Targeting

If you want to improve targeting, first configure the **`HyBidTargetingModel`** object that you want to pass on and then invoke the following method:

**Swift:**
```swift
var targeting = HyBidTargetingModel()
targeting.age = <AGE>
targeting.interests = <ARRAY_OF_THE_INTERESTS>
targeting.gender = "<GENDER>"     // "f" for female, "m" for male
HyBid.setTargeting(targeting)
```

**Objective-C:**
```objective-c
HyBidTargetingModel *targeting = [[HyBidTargetingModel alloc] init];
targeting.age = <AGE>;
targeting.interests = <ARRAY_OF_THE_INTERESTS>;
targeting.gender = "<GENDER>";     // "f" for female, "m" for male
[HyBid setTargeting:targeting];
```


## Logging

You can control the level of log that you want to see in your console. As default **`HyBidLogger`** is set to **`HyBidLogLevelInfo`**. There are 5 HyBidLogLevels;
- `HyBidLogLevelNone`
- `HyBidLogLevelError`
- `HyBidLogLevelWarning`
- `HyBidLogLevelInfo`
- `HyBidLogLevelDebug`

If you want to set a different `HyBidLogLevel` in your app, the best place to do it, is before the HyBid initialization part.

**Swift:**
```swift
HyBidLogger.setLogLevel(HyBidLogLevelInfo)
```

**Objective-C:**
```objective-c
HyBidLogger setLogLevel:HyBidLogLevelInfo];
```

***
**[<- Home](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Setup GAM (DFP)](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-GAM-(DFP))**