Leaderboard Ads will be rendered using **DFPBannerView** through the **`HyBidDFPHeaderBiddingLeaderboardCustomEvent`** adapter.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard
* **`DFP Ad Unit ID`** for the **Ad Placement** that you want to request.

## Demo App
You can find a demo app with code samples for this type of integration [here](https://github.com/pubnative/hybid-ios-gam-header-bidding-demo).

## Create a DFPBannerView

1. Declare a **`DFPBannerView *dfpLeaderboard`** property.

**Swift:**
```swift
var dfpLeaderboard: DFPBannerView!
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) DFPBannerView *dfpLeaderboard;
```

2. Instantiate the property that you have declared, and also set your **`DFP Ad Unit ID`**.

**Swift:**
```swift
self.dfpLeaderboard = DFPBannerView(adSize: kGADAdSizeLeaderboard)
self.dfpLeaderboard.adUnitID = <YOUR DFP AD UNIT ID HERE>
```

**Objective-C:**
```objective-c
self.dfpLeaderboard = [[DFPBannerView alloc] initWithAdSize:kGADAdSizeLeaderboard];
self.dfpLeaderboard.adUnitID = <YOUR DFP AD UNIT ID HERE>;
```

3. Register your view controller as the **`dfpLeaderboard`**'s delegate (**`GADBannerViewDelegate`**).

**Swift:**
```swift
self.dfpLeaderboard.delegate = self
```

**Objective-C:**
```objective-c
self.dfpLeaderboard.delegate = self;
```

4. Register your view controller as the **`dfpLeaderboard`**'s `rootViewController`.

**Swift:**
```swift
self.dfpLeaderboard.rootViewController = self
```

**Objective-C:**
```objective-c
self.dfpLeaderboard.rootViewController = self;
```

For more information about DFP Leaderboard integration, you can refer to the [DFP Guide](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/banner) as well.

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

## Request Ad from DFP

After the ad is successfully received from PubNative, the request should be made to DFP with some parameters that will help the ad be chosen properly in the DFP waterfall.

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
        let request = DFPRequest()
        request.customTargeting = HyBidHeaderBiddingUtils.createHeaderBiddingKeywordsDictionary(with: ad, with: TWO_DECIMAL_PLACES)
        self.dfpLeaderboard.load(request)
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
        DFPRequest *request = [DFPRequest request];
        request.customTargeting = [HyBidHeaderBiddingUtils createHeaderBiddingKeywordsDictionaryWithAd:ad withKeywordMode:TWO_DECIMAL_PLACES];
        [self.dfpLeaderboard loadRequest:request];
    }
}

- (void)request:(HyBidAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
}
```

After making this request to DFP, it will run its waterfall and if the line item targeted by our keywords gets chosen, the **`HyBidDFPHeaderBiddingLeaderboardCustomEvent`** adapter will be called to render the ad.

***
**[<- Setup DFP](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-GAM-(DFP))&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Banner Ads (Pre Google Mobile Ads SDK v: 8.0.0)](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/DFP-Banner-Ads-(Pre-Google-Mobile-Ads-SDK-v:-8.0.0))**