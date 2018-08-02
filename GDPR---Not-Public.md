If your app will have European Union users, it should comply with the General Data Protection Regulation (GDPR). This means you need to ask for the user’s consent before collecting their private data. 

The PubNative Lite SDK is GDPR compliant, however, a few steps are necessary to collect the user’s consent and therefore provide a more personalized ad experience, therefore, higher payouts.

## Initialization Overview

Upon initialization, the SDK follows this flow:
1. Initialize the SDK using the app token.
2. Check the location from where the user is connected using the IP address and an external service (ip-api.com).
3. If the country the app is connecting from is inside the GDPR jurisdiction zone, then set a flag that defines that the SDK needs user consent before keeping the data.
4. Execute initialization callback to notify that initialization happened successfully.

The consent dialog will not show if you attempt to call it for a user that PubNative has determined is outside of the European Economic Area, the United Kingdom, or Switzerland. Please keep this in mind when testing outside of those regions. You have 2 options for getting the consent from your users: **PubNative Owned** and **Publisher Owned**.

For both of the options, do not forget to import **`PubnativeLite`** into your class.

**Swift:**
```swift
import PubnativeLite
```

**Objective-C:**
```objective-c
#import <PubnativeLite/PubnativeLite.h>
```

## PubNative Owned Consent

This way to request displays a screen included in the PubNative Lite SDK which shows PubNative’s consent page and allows users to opt-in or opt-out.

Once the screen is showed and the user interacts with it, the SDK itself handles the responses of the user and notifies the PubNative server if the user opted in or out regarding the processing of their data.

1. Check if you should show the consent dialog:

**Swift:**
```swift
PNLiteUserDataManager.sharedInstance().shouldAskConsent()
```

**Objective-C:**
```objective-c
[[PNLiteUserDataManager sharedInstance] shouldAskConsent];
```

2. Depending on the return value for `shouldAskConsent`, show the consent request screen:

**Swift:**
```swift
PNLiteUserDataManager.sharedInstance().showConsentRequestScreen()
```

**Objective-C:**
```objective-c
[[PNLiteUserDataManager sharedInstance] showConsentRequestScreen];
```
## Publisher Owned Consent

If you implement your own mechanism to collect consent in your app, then you need to user PubNative’s vendor list and privacy policy to obtain consent on their behalf.

1. Check if you should show the consent dialog:

**Swift:**
```swift
PNLiteUserDataManager.sharedInstance().shouldAskConsent()
```

**Objective-C:**
```objective-c
[[PNLiteUserDataManager sharedInstance] shouldAskConsent];
```

2. Get the current vendor list link:

**Swift:**
```swift
PNLiteUserDataManager.sharedInstance().vendorListLink()
```

**Objective-C:**
```objective-c
[[PNLiteUserDataManager sharedInstance] vendorListLink];
```

3. Get the privacy policy link:

**Swift:**
```swift
PNLiteUserDataManager.sharedInstance().privacyPolicyLink()
```

**Objective-C:**
```objective-c
[[PNLiteUserDataManager sharedInstance] privacyPolicyLink];
```

4. Then, depending on whether the user has given consent, call one of the below methods to let the PNLite SDK know:

**Swift:**
```swift
// Call this to let PubNative know the user has granted consent
PNLiteUserDataManager.sharedInstance().grantConsent()

// Call this to let PubNative know the user has revoked consent
PNLiteUserDataManager.sharedInstance().denyConsent()
```

**Objective-C:**
```objective-c
// Call this to let PubNative know the user has granted consent
[[PNLiteUserDataManager sharedInstance] grantConsent];

// Call this to let PubNative know the user has revoked consent
[[PNLiteUserDataManager sharedInstance] denyConsent];
```