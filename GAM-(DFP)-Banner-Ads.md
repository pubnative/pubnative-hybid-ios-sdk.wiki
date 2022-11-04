Banner Ads will be rendered using **GAMBannerView** through the **`HyBidGAMBannerCustomEvent`** adapter.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard
* **`GAM (DFP) Ad Unit ID`** for the **Ad Placement** that you want to request.

## Demo App
You can find a demo app with code samples for this type of integration [here](https://github.com/pubnative/hybid-ios-gam-header-bidding-demo).

## Create a GAMBannerView

1. Declare a **`GAMBannerView *gamBanner`** property.

**Swift:**
```swift
var gamBanner: GAMBannerView!
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) GAMBannerView *gamBanner;
```

2. Instantiate the property that you have declared, and also set your **`GAM (DFP) Ad Unit ID`**.

**Swift:**
```swift
self.gamBanner = GAMBannerView(adSize: kGADAdSizeBanner)
self.gamBanner.adUnitID = <YOUR GAM (DFP) AD UNIT ID HERE>
```

**Objective-C:**
```objective-c
self.gamBanner = [[GAMBannerView alloc] initWithAdSize:kGADAdSizeBanner];
self.gamBanner.adUnitID = <YOUR GAM (DFP) AD UNIT ID HERE>;
```

3. Register your view controller as the **`gamBanner`**'s delegate (**`GADBannerViewDelegate`**).

**Swift:**
```swift
self.gamBanner.delegate = self
```

**Objective-C:**
```objective-c
self.gamBanner.delegate = self;
```

4. Register your view controller as the **`gamBanner`**'s `rootViewController`.

**Swift:**
```swift
self.gamBanner.rootViewController = self
```

**Objective-C:**
```objective-c
self.gamBanner.rootViewController = self;
```

For more information about GAM (DFP) Banner integration, you can refer to the [GAM (DFP) Guide](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/banner) as well.

## Create HyBid Ad Request

1. Import **`HyBid`** into your class.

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

## Request Ad from GAM (DFP)

After the ad is successfully received from PubNative, the request should be made to GAM (DFP) with some parameters that will help the ad be chosen properly in the GAM (DFP) waterfall.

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
        let request = GAMRequest()
        request.customTargeting = HyBidHeaderBiddingUtils.createHeaderBiddingKeywordsDictionary(with: ad, with: TWO_DECIMAL_PLACES)
        self.gamBanner.load(request)
    }
    
    func request(_ request: HyBidAdRequest!, didFailWithError error: Error!)
    {
        print("Request\(request) failed with error: \(error.localizedDescription)")  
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
        GAMRequest *request = [GAMRequest request];
        request.customTargeting = [HyBidHeaderBiddingUtils createHeaderBiddingKeywordsDictionaryWithAd:ad withKeywordMode:TWO_DECIMAL_PLACES];
        [self.gamBanner loadRequest:request];
    }
}

- (void)request:(HyBidAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
}
```

After making this request to GAM (DFP), it will run its waterfall and if the line item targeted by our keywords gets chosen, the **`HyBidGAMBannerCustomEvent`** adapter will be called to render the ad.

***
**[<- Leaderboard Ads](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/GAM-(DFP)-Leaderboard-Ads)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> MRect Ads](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/GAM-(DFP)-MRect-Ads)**