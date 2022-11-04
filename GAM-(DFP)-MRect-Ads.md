MRect Ads will be rendered using **GAMBannerView** through the **`HyBidGAMMRectCustomEvent`** adapter.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard
* **`GAM (DFP) Ad Unit ID`** for the **Ad Placement** that you want to request.

## Demo App
You can find a demo app with code samples for this type of integration [here](https://github.com/pubnative/hybid-ios-gam-header-bidding-demo).

## Create a GAMBannerView

1. Declare a **`GAMBannerView *gamMrect`** property.

**Swift:**
```swift
var gamMrect: GAMBannerView!
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) GAMBannerView *gamMrect;
```

2. Instantiate the property that you have declared, and also set your **`GAM (DFP) Ad Unit ID`**.

**Swift:**
```swift
self.gamMrect = GAMBannerView(adSize: kGADAdSizeMediumRectangle)
self.gamMrect.adUnitID = <YOUR GAM (DFP) AD UNIT ID HERE>
```

**Objective-C:**
```objective-c
self.gamMrect = [[GAMBannerView alloc] initWithAdSize:kGADAdSizeMediumRectangle];
self.gamMrect.adUnitID = <YOUR GAM (DFP) AD UNIT ID HERE>;
```

3. Register your view controller as the **`gamMrect`**'s delegate (**`GADBannerViewDelegate`**).

**Swift:**
```swift
self.gamMrect.delegate = self
```

**Objective-C:**
```objective-c
self.gamMrect.delegate = self;
```

4. Register your view controller as the **`gamMrect`**'s `rootViewController`.

**Swift:**
```swift
self.gamMrect.rootViewController = self
```

**Objective-C:**
```objective-c
self.gamMrect.rootViewController = self;
```

For more information about GAM (DFP) MRect integration, you can refer to the [GAM (DFP) Guide](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/banner) as well.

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

2. Declare a **`HyBidAdRequest *mRectAdRequest`** property.

**Swift:**
```swift
var mRectAdRequest =  HyBidAdRequest()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) HyBidAdRequest *mRectAdRequest;
```

3. Instantiate the property that you have declared. Before making a request, set its **`adSize`** property. After this, you can request an Ad by, passing your **`Ad Zone ID`** and also your registered view controller as the **`mRectAdRequest`**'s delegate (**`HyBidAdRequestDelegate`**).

**Swift:**
```swift
self.mRectAdRequest.adSize = HyBidAdSize.size_300x250
self.mRectAdRequest.requestAd(with: self, withZoneID: <YOUR AD ZONE ID HERE>)
```

**Objective-C:**
```objective-c
self.mRectAdRequest = [[HyBidAdRequest alloc] init];
self.mRectAdRequest.adSize = HyBidAdSize.SIZE_300x250;
[self.mRectAdRequest requestAdWithDelegate:self withZoneID:<YOUR AD ZONE ID HERE>];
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
        self.gamMrect.load(request)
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
    
    if (request == self.mRectAdRequest) {
        GAMRequest *request = [GAMRequest request];
        request.customTargeting = [HyBidHeaderBiddingUtils createHeaderBiddingKeywordsDictionaryWithAd:ad withKeywordMode:TWO_DECIMAL_PLACES];
        [self.gamMrect loadRequest:request];
    }
}

- (void)request:(HyBidAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
}
```

After making this request to GAM (DFP), it will run its waterfall and if the line item targeted by our keywords gets chosen, the **`HyBidGAMMRectCustomEvent`** adapter will be called to render the ad.

***
**[<- Banner Ads](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/GAM-(DFP)-Banner-Ads)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Interstitial Ads](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/GAM-(DFP)-Interstitial-Ads)**