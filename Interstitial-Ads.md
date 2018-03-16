Interstitial Ads will be rendered using **MPInterstitialAdController** through the **`PNLiteMoPubInterstitialCustomEvent`** adapter.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard
* **`MoPub Ad Unit ID`** for the **Ad Placement** that you want to request.

## Create MoPub Interstitial

1. Declare a **`MPInterstitialAdController *moPubInterstitial`** property.

**Objective-C:**
```objective-c
@property (nonatomic, strong) MPInterstitialAdController *moPubInterstitial;
```

2. Instantiate the property that you have declared, passing in your **`MoPub Ad Unit ID`**.

**Objective-C:**
```objective-c
self.moPubInterstitial = [MPInterstitialAdController interstitialAdControllerForAdUnitId:<YOUR MoPUB AD UNIT ID HERE>];
```

3. Register your view controller as the **`moPubInterstitial`**'s delegate (**`MPInterstitialAdControllerDelegate`**).

**Objective-C:**
```objective-c
self.moPubInterstitial.delegate = self;
```

For more information about MoPub Interstitial integration, you can refer to the [MoPub Documentation](https://developers.mopub.com/docs/ios/interstitial/) as well.

## Create PN Lite Ad Request

1. Import **`<PubnativeLite/PubnativeLite.h>`** into your class.

**Objective-C:**
```objective-c
#import <PubnativeLite/PubnativeLite.h>
```

2. Declare a **`PNLiteInterstitialAdRequest *interstitialAdRequest`** property.

**Objective-C:**
```objective-c
@property (nonatomic, strong) PNLiteInterstitialAdRequest *interstitialAdRequest;
```

3. Instantiate the property that you have declared. After this, you can request an Ad by, passing your **`Ad Zone ID`** and also your registered view controller as the **`interstitialAdRequest`**'s delegate (**`PNLiteAdRequestDelegate`**).

**Objective-C:**
```objective-c
self.interstitialAdRequest = [[PNLiteInterstitialAdRequest alloc] init];
[self.interstitialAdRequest requestAdWithDelegate:self withZoneID:<YOUR AD ZONE ID HERE>];
```

## Request Ad from MoPub

After the ad is successfully received from PubNative, the request should be made to MoPub with some parameters that will help the ad be chosen properly in the MoPub waterfall.

The **`PNLitePrebidUtils`** must be used so that the SDK can generate the proper keywords for the received ad.

**Objective-C:**
```objective-c

#pragma mark - PNLiteAdRequestDelegate

- (void)requestDidStart:(PNLiteAdRequest *)request
{
    NSLog(@"Request %@ started:",request);
}

- (void)request:(PNLiteAdRequest *)request didLoadWithAd:(PNLiteAd *)ad
{
    NSLog(@"Request loaded with ad: %@",ad);

    [self.moPubInterstitial setKeywords:[PNLitePrebidUtils createPrebidKeywordsWithAd:ad withZoneID:<YOUR AD ZONE ID HERE>]];
    [self.moPubInterstitial loadAd];
}

- (void)request:(PNLiteAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
}
```

After making this request to MoPub, it will run its waterfall and if the line item targeted by our keywords gets chosen, the **`PNLiteMoPubInterstitialCustomEvent`** adapter will be called to render the ad.

If the ad is ready to be shown, call **`showFromViewController:`** on the interstitial, passing in your view controller.

**Objective-C:**
```objective-c
#pragma mark - MPInterstitialAdControllerDelegate

- (void)interstitialDidLoadAd:(MPInterstitialAdController *)interstitial
{
    NSLog(@"interstitialDidLoadAd");
    [self.moPubInterstitial showFromViewController:self];
}
```
***
**[<- MRect Ads](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/MRect-Ads)**