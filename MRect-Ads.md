MRect Ads will be rendered using **MPAdView** through the **`PNLiteMoPubMRectCustomEvent`** adapter.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard
* **`MoPub Ad Unit ID`** for the **Ad Placement** that you want to request.

## Create MoPub AdView

1. Declare a **`MPAdView *moPubMrect`** property.

**Objective-C:**
```objective-c
@property (nonatomic, strong) MPAdView *moPubMrect;
```

2. Instantiate the property that you have declared, passing in your **`MoPub Ad Unit ID`**.

**Objective-C:**
```objective-c
    self.moPubMrect = [[MPAdView alloc] initWithAdUnitId:<YOUR MoPUB AD UNIT ID HERE>
                                                    size:MOPUB_MEDIUM_RECT_SIZE];
```

3. Register your view controller as the **`moPubMrect`**'s delegate (**`MPAdViewDelegate`**).

**Objective-C:**
```objective-c
    self.moPubMrect.delegate = self;
```

4. Make sure to call **`stopAutomaticallyRefreshingContents`** method.

**Objective-C:**
```objective-c
    [self.moPubMrect stopAutomaticallyRefreshingContents];
```

5. Implement the **`MPAdViewDelegate`**'s **`viewControllerForPresentingModalView`** method. Typically your controller can simply return **`self`**.

**Objective-C:**
```objective-c
#pragma mark - <MPAdViewDelegate>

- (UIViewController *)viewControllerForPresentingModalView
{
    return self;
}
```

For more information about MoPub MRect integration, you can refer to the [MoPub Documentation](https://developers.mopub.com/docs/ios/banner/) as well.

## Create PN Lite Ad Request

1. Import **`<PubnativeLite/PubnativeLite.h>`** into your class.

**Objective-C:**
```objective-c
#import <PubnativeLite/PubnativeLite.h>
```

2. Declare a **`PNLiteMRectAdRequest *mRectAdRequest`** property.

**Objective-C:**
```objective-c
@property (nonatomic, strong) PNLiteMRectAdRequest *mRectAdRequest;
```

3. Instantiate the property that you have declared. After this, you can request an Ad by, passing your **`Ad Zone ID`** and also your registered view controller as the **`mRectAdRequest`**'s delegate (**`PNLiteAdRequestDelegate`**).

**Objective-C:**
```objective-c
    self.mRectAdRequest = [[PNLiteMRectAdRequest alloc] init];
    [self.mRectAdRequest requestAdWithDelegate:self withZoneID:<YOUR AD ZONE ID HERE>];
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
    
    if (request == self.mRectAdRequest) {
        [self.moPubMrect setKeywords:[PNLitePrebidUtils createPrebidKeywordsWithAd:ad withZoneID:<YOUR AD ZONE ID HERE>]];
        [self.moPubMrect loadAd];
    }
}

- (void)request:(PNLiteAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
}
```

After making this request to MoPub, it will run its waterfall and if the line item targeted by our keywords gets chosen, the **`PNLiteMoPubMRectCustomEvent`** adapter will be called to render the ad.

***
**[<- Banner Ads](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/Banner-Ads)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Interstitial Ads](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/Interstitial-Ads)**