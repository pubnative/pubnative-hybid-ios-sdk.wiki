MRect Ads will be rendered using **MPAdView** through the **`PNLiteMoPubMRectCustomEvent`** adapter.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard
* **`MoPub Ad Unit ID`** for the **Ad Placement** that you want to request.

## Create MoPub AdView

1. Declare a **`MPAdView *moPubMrect`** property.

**Swift:**
```swift
var moPubMrect = MPAdView()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) MPAdView *moPubMrect;
```

2. Instantiate the property that you have declared, passing in your **`MoPub Ad Unit ID`**.

**Swift:**
```swift
self.moPubMrect = MPAdView (adUnitId: <YOUR MoPUB AD UNIT ID HERE>, size: MOPUB_MEDIUM_RECT_SIZE)
```

**Objective-C:**
```objective-c
self.moPubMrect = [[MPAdView alloc] initWithAdUnitId:<YOUR MoPUB AD UNIT ID HERE>
                                                size:MOPUB_MEDIUM_RECT_SIZE];
```

3. Register your view controller as the **`moPubMrect`**'s delegate (**`MPAdViewDelegate`**).

**Swift:**
```swift
self.moPubMrect.delegate = self
```

**Objective-C:**
```objective-c
self.moPubMrect.delegate = self;
```

4. Make sure to call **`stopAutomaticallyRefreshingContents`** method.

```swift
self.moPubMrect.stopAutomaticallyRefreshingContents()
```

**Objective-C:**
```objective-c
[self.moPubMrect stopAutomaticallyRefreshingContents];
```

5. Implement the **`MPAdViewDelegate`**'s **`viewControllerForPresentingModalView`** method. Typically your controller can simply return **`self`**.

**Swift:**
```swift
extension ViewController : MPAdViewDelegate
{
    func viewControllerForPresentingModalView() -> UIViewController!
    {
        return self
    }
}
```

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

1. Import **`PubnativeLite`** into your class.

**Swift:**
```swift
import PubnativeLite
```

**Objective-C:**
```objective-c
#import <PubnativeLite/PubnativeLite.h>
```

2. Declare a **`PNLiteMRectAdRequest *mRectAdRequest`** property.

**Swift:**
```swift
var mRectAdRequest =  PNLiteMRectAdRequest()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) PNLiteMRectAdRequest *mRectAdRequest;
```

3. Instantiate the property that you have declared. After this, you can request an Ad by, passing your **`Ad Zone ID`** and also your registered view controller as the **`mRectAdRequest`**'s delegate (**`PNLiteAdRequestDelegate`**).

**Swift:**
```swift
self.mRectAdRequest.requestAd(with: self, withZoneID: <YOUR AD ZONE ID HERE>)
```

**Objective-C:**
```objective-c
self.mRectAdRequest = [[PNLiteMRectAdRequest alloc] init];
[self.mRectAdRequest requestAdWithDelegate:self withZoneID:<YOUR AD ZONE ID HERE>];
```

## Request Ad from MoPub

After the ad is successfully received from PubNative, the request should be made to MoPub with some parameters that will help the ad be chosen properly in the MoPub waterfall.

The **`PNLitePrebidUtils`** must be used so that the SDK can generate the proper keywords for the received ad.

**Swift:**
```swift
extension ViewController : PNLiteAdRequestDelegate
{
    func requestDidStart(_ request: PNLiteAdRequest!)
    {
        print("Request\(request) started")   
    }
    
    func request(_ request: PNLiteAdRequest!, didLoadWith ad: PNLiteAd!)
    {
        print("Request loaded with ad: \(ad)")
        if (request == mRectAdRequest) {
        self.moPubMrect.keywords = PNLitePrebidUtils.createPrebidKeywordsString(with: ad, withZoneID: <YOUR AD ZONE ID HERE>)
        self.moPubMrect.loadAd()
        }
    }
    
    func request(_ request: PNLiteAdRequest!, didFailWithError error: Error!)
    {
        print("Request\(request) failed with error: \(error.localizedDescription)")
        self.moPubMrect.loadAd()  
    }
}
```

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
        [self.moPubMrect setKeywords:[PNLitePrebidUtils createPrebidKeywordsStringWithAd:ad withZoneID:<YOUR AD ZONE ID HERE>]];
        [self.moPubMrect loadAd];
    }
}

- (void)request:(PNLiteAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
    [self.moPubMrect loadAd];
}
```

After making this request to MoPub, it will run its waterfall and if the line item targeted by our keywords gets chosen, the **`PNLiteMoPubMRectCustomEvent`** adapter will be called to render the ad.

***
**[<- Banner Ads](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/MoPub-Banner-Ads)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Interstitial Ads](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/MoPub-Interstitial-Ads)**