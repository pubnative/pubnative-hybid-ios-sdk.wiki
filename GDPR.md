The consent dialog will not show if you attempt to call it for a user that PubNative has determined is outside of the European Economic Area, the United Kingdom, or Switzerland. Please keep this in mind when testing outside of those regions. You have 2 options for getting the consent from your users: **PubNative-Owned** and **Publisher-Owned**.

For both of the options, do not forget to import **`PubnativeLite`** into your class.

**Swift:**
```swift
import PubnativeLite
```

**Objective-C:**
```objective-c
#import <PubnativeLite/PubnativeLite.h>
```

## PubNative-Owned Consent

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
## Publisher-Owned Consent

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

// Call this to let PubNative know the user has revoked consent.
PNLiteUserDataManager.sharedInstance().denyConsent()
```

**Objective-C:**
```objective-c
// Call this to let PubNative know the user has granted consent
[[PNLiteUserDataManager sharedInstance] grantConsent];

// Call this to let PubNative know the user has revoked consent.
[[PNLiteUserDataManager sharedInstance] denyConsent];
```