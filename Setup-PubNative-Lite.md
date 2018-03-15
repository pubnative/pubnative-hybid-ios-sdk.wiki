## Initialise SDK

Add the **`PubnativeLite.framework`** to your code.

**Objective-C:**
```objective-c
#import <PubnativeLite/PubnativeLite.h>
```

In order to initialize a request, you must call **`init()`** before requesting for ads.

**Objective-C:**
```objective-c
[PubnativeLite initWithAppToken:@"<YOUR_APP_TOKEN_HERE>"];
```

## Advanced Configurations

There are certain parameters that should be configured in the SDK before doing any type of interaction with it. Ensure to configure these parameters only 1 per session.

### If your app is COPPA compliant:

**Objective-C:**
```objective-c
[PubnativeLite setCoppa:BOOL];
```

### Test Mode

In development, you should set Test Mode as **`true`** for our SDK and disable it in the release. It allows not to track impressions and tracks on the server side of development application:

**Objective-C:**
```objective-c
[PubnativeLite setTestMode:BOOL];
```

### Targeting

If you want to improve targeting, first configure the **`PNLiteTargetingModel`** object that you want to pass on and then invoke the following method:

**Objective-C:**
```objective-c
PNLiteTargetingModel *targeting = [[PNLiteTargetingModel alloc] init];
targeting.age = <AGE>;
targeting.interests = <ARRAY_OF_THE_INTERESTS>;
targeting.gender = "<GENDER>";     // "f" for female, "m" for male
[PubnativeLite setTargeting:targeting];
```

***
**[<- Home](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Setup MoPub](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/Setup-MoPub)**