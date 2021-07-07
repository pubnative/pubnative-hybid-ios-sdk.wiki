Banner Ads will be rendered using **MPAdView** through the **`HyBidMoPubHeaderBiddingBannerCustomEvent`** adapter.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard
* **`MoPub Ad Unit ID`** for the **Ad Placement** that you want to request.

## Demo App
You can find a demo app with code samples for this type of integration [here](https://github.com/pubnative/hybid-ios-mopub-header-bidding-demo).

## Create MoPub AdView

1. Declare a **`MPAdView *moPubBanner`** property.

**Swift:**
```swift
var moPubBanner = MPAdView()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) MPAdView *moPubBanner;
```

2. Instantiate the property that you have declared, passing in your **`MoPub Ad Unit ID`**.

**Swift:**
```swift
self.moPubBanner = MPAdView(adUnitId: "<YOUR MoPUB AD UNIT ID HERE>")
self.moPubBanner.frame = CGRect(x: 0, y: 0, width: 320, height: 50)
```

**Objective-C:**
```objective-c
self.moPubBanner = [[MPAdView alloc] initWithAdUnitId:@"<YOUR MoPUB AD UNIT ID HERE>"];
[self.moPubBanner setFrame:CGRectMake(0, 0, 320, 50)];
```

3. Register your view controller as the **`moPubBanner`**'s delegate (**`MPAdViewDelegate`**).

**Swift:**
```swift
self.moPubBanner.delegate = self
```

**Objective-C:**
```objective-c
self.moPubBanner.delegate = self;
```

4. Make sure to call **`stopAutomaticallyRefreshingContents`** method.

**Swift:**
```swift
self.moPubBanner.stopAutomaticallyRefreshingContents()
```

**Objective-C:**
```objective-c
[self.moPubBanner stopAutomaticallyRefreshingContents];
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

For more information about MoPub Banner integration, you can refer to the [MoPub Documentation](https://developers.mopub.com/docs/ios/banner/) as well.

## Create HyBid Ad Request

1. Import **`HyBid`** into your class.

**Swift:**
```swift
import HyBid
```

**Objective-C:**
```objective-c
#import <HyBid/HyBid.h>
```

2. Declare a **`HyBidAdRequest *bannerAdRequest`** property.

**Swift:**
```swift
var bannerAdRequest =  HyBidAdRequest()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) HyBidAdRequest *bannerAdRequest;
```

3. Instantiate the property that you have declared. Before making a request, set its **`adSize`** property. After this, you can request an Ad by, passing your **`Ad Zone ID`** and also your registered view controller as the **`bannerAdRequest`**'s delegate (**`HyBidAdRequestDelegate`**).

**Swift:**
```swift
self.bannerAdRequest.adSize = HyBidAdSize.size_320x50
self.bannerAdRequest.requestAd(with: self, withZoneID: <YOUR AD ZONE ID HERE>)
```

**Objective-C:**
```objective-c
self.bannerAdRequest = [[HyBidAdRequest alloc] init];
self.bannerAdRequest.adSize = HyBidAdSize.SIZE_320x50;
[self.bannerAdRequest requestAdWithDelegate:self withZoneID:<YOUR AD ZONE ID HERE>];
```

## Request Ad from MoPub

After the ad is successfully received from PubNative, the request should be made to MoPub with some parameters that will help the ad be chosen properly in the MoPub waterfall.

The **`HyBidHeaderBiddingUtils`** must be used so that the SDK can generate the proper keywords for the received ad.

**Swift:**
```swift
extension ViewController : HyBidAdRequestDelegate
{
    func requestDidStart(_ request: HyBidAdRequest!)
    {
        print("Request\(request) started")   
    }
    
    func request(_ request: HyBidAdRequest!, didLoadWith ad: HyBidAd!)
    {
        print("Request loaded with ad: \(ad)")

    if (request == self.bannerAdRequest) {
        self.moPubBanner.keywords = HyBidHeaderBiddingUtils.createHeaderBiddingKeywordsString(with: ad, with: TWO_DECIMAL_PLACES)
        self.moPubBanner.loadAd()
    }
    }
    
    func request(_ request: HyBidAdRequest!, didFailWithError error: Error!)
    {
        print("Request\(request) failed with error: \(error.localizedDescription)")  
        self.moPubBanner.loadAd()
    }
}
```

**Objective-C:**
```objective-c

#pragma mark - HyBidAdRequestDelegate

- (void)requestDidStart:(HyBidAdRequest *)request
{
    NSLog(@"Request %@ started:",request);
}

- (void)request:(HyBidAdRequest *)request didLoadWithAd:(HyBidAd *)ad
{
    NSLog(@"Request loaded with ad: %@",ad);
    
    if (request == self.bannerAdRequest) {
        [self.moPubBanner setKeywords:[HyBidHeaderBiddingUtils createHeaderBiddingKeywordsStringWithAd:ad withKeywordMode:TWO_DECIMAL_PLACES]];
        [self.moPubBanner loadAd];
    }
}

- (void)request:(HyBidAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
    [self.moPubBanner loadAd];
}
```

After making this request to MoPub, it will run its waterfall and if the line item targeted by our keywords gets chosen, the **`HyBidMoPubHeaderBiddingBannerCustomEvent`** adapter will be called to render the ad.

***
**[<- Leaderboard Ads](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/MoPub-Leaderboard-Ads)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> MRect Ads](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/MoPub-MRect-Ads)**