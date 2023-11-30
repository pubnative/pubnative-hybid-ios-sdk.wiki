Leaderboard Ads will be rendered using **GAMBannerView** through the **`HyBidGAMLeaderboardCustomEvent`** adapter.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard
* **`GAM (DFP) Ad Unit ID`** for the **Ad Placement** that you want to request.

## Demo App
You can find a demo app with code samples for this type of integration [here](https://github.com/pubnative/hybid-ios-gam-header-bidding-demo).

## Create a GAMBannerView

1. Declare a **`GAMBannerView *gamLeaderboard`** property.

**Swift:**
```swift
var gamLeaderboard: GAMBannerView!
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) GAMBannerView *gamLeaderboard;
```

2. Instantiate the property that you have declared, and also set your **`GAM (DFP) Ad Unit ID`**.

**Swift:**
```swift
self.gamLeaderboard = GAMBannerView(adSize: kGADAdSizeLeaderboard)
self.gamLeaderboard.adUnitID = <YOUR GAM (DFP) AD UNIT ID HERE>
```

**Objective-C:**
```objective-c
self.gamLeaderboard = [[GAMBannerView alloc] initWithAdSize:kGADAdSizeLeaderboard];
self.gamLeaderboard.adUnitID = <YOUR GAM (DFP) AD UNIT ID HERE>;
```

3. Register your view controller as the **`gamLeaderboard`**'s delegate (**`GADBannerViewDelegate`**).

**Swift:**
```swift
self.gamLeaderboard.delegate = self
```

**Objective-C:**
```objective-c
self.gamLeaderboard.delegate = self;
```

4. Register your view controller as the **`gamLeaderboard`**'s `rootViewController`.

**Swift:**
```swift
self.gamLeaderboard.rootViewController = self
```

**Objective-C:**
```objective-c
self.gamLeaderboard.rootViewController = self;
```

For more information about GAM (DFP) Leaderboard integration, you can refer to the [GAM (DFP) Guide](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/banner) as well.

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

2. Declare a **`HyBidAdRequest *leaderboardAdRequest`** property.

**Swift:**
```swift
var leaderboardAdRequest =  HyBidAdRequest()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) HyBidAdRequest *leaderboardAdRequest;
```

3. Instantiate the property that you have declared. Before making a request, set its **`adSize`** property. After this, you can request an Ad by, passing your **`Ad Zone ID`** and also your registered view controller as the **`leaderboardAdRequest`**'s delegate (**`HyBidAdRequestDelegate`**).

**Swift:**
```swift
self.leaderboardAdRequest.adSize = HyBidAdSize.size_728x90
self.leaderboardAdRequest.requestAd(with: self, withZoneID: <YOUR AD ZONE ID HERE>)
```

**Objective-C:**
```objective-c
self.leaderboardAdRequest = [[HyBidAdRequest alloc] init];
self.leaderboardAdRequest.adSize = HyBidAdSize.SIZE_728x90;
[self.leaderboardAdRequest requestAdWithDelegate:self withZoneID:<YOUR AD ZONE ID HERE>];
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
        self.leaderboardAdRequest.load(request)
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
    
    if (request == self.leaderboardAdRequest) {
        GAMRequest *request = [GAMRequest request];
        request.customTargeting = [HyBidHeaderBiddingUtils createHeaderBiddingKeywordsDictionaryWithAd:ad withKeywordMode:TWO_DECIMAL_PLACES];
        [self.leaderboardAdRequest loadRequest:request];
    }
}

- (void)request:(HyBidAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
}
```

After making this request to GAM (DFP), it will run its waterfall and if the line item targeted by our keywords gets chosen, the **`HyBidGAMLeaderboardCustomEvent`** adapter will be called to render the ad.

***
**[<- Banner Ads](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/GAM-(DFP)-Banner-Ads)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Interstitial Ads](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/GAM-(DFP)-Interstitial-Ads)**