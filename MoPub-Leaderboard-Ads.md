Leaderboard Ads will be rendered using **MPAdView** through the **`HyBidMoPubHeaderBiddingLeaderboardCustomEvent`** adapter.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard
* **`MoPub Ad Unit ID`** for the **Ad Placement** that you want to request.

## Demo App
You can find a demo app with code samples for this type of integration [here](https://github.com/pubnative/hybid-ios-mopub-header-bidding-demo).

## Create MoPub AdView

1. Declare a **`MPAdView *moPubLeaderboard`** property.

**Swift:**
```swift
var moPubLeaderboard = MPAdView()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) MPAdView *moPubLeaderboard;
```

2. Instantiate the property that you have declared, passing in your **`MoPub Ad Unit ID`**.

**Swift:**
```swift
self.moPubLeaderboard = MPAdView(adUnitId: "<YOUR MoPUB AD UNIT ID HERE>")
self.moPubLeaderboard.frame = CGRect(x: 0, y: 0, width: 728, height: 90)
```

**Objective-C:**
```objective-c
self.moPubLeaderboard = [[MPAdView alloc] initWithAdUnitId:@"<YOUR MoPUB AD UNIT ID HERE>"];
[self.moPubLeaderboard setFrame:CGRectMake(0, 0, 728, 90)];
```

3. Register your view controller as the **`moPubLeaderboard`**'s delegate (**`MPAdViewDelegate`**).

**Swift:**
```swift
self.moPubLeaderboard.delegate = self
```

**Objective-C:**
```objective-c
self.moPubLeaderboard.delegate = self;
```

4. Make sure to call **`stopAutomaticallyRefreshingContents`** method.

**Swift:**
```swift
self.moPubLeaderboard.stopAutomaticallyRefreshingContents()
```

**Objective-C:**
```objective-c
[self.moPubLeaderboard stopAutomaticallyRefreshingContents];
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

For more information about MoPub Leaderboard integration, you can refer to the [MoPub Documentation](https://developers.mopub.com/docs/ios/banner/) as well.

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

    if (request == self.leaderboardAdRequest) {
        self.moPubLeaderboard.keywords = HyBidHeaderBiddingUtils.createHeaderBiddingKeywordsString(with: ad, with: TWO_DECIMAL_PLACES)
        self.moPubLeaderboard.loadAd()
    }
    }
    
    func request(_ request: HyBidAdRequest!, didFailWithError error: Error!)
    {
        print("Request\(request) failed with error: \(error.localizedDescription)")  
        self.moPubLeaderboard.loadAd()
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
        [self.moPubLeaderboard setKeywords:[HyBidHeaderBiddingUtils createHeaderBiddingKeywordsStringWithAd:ad withKeywordMode:TWO_DECIMAL_PLACES]];
        [self.moPubLeaderboard loadAd];
    }
}

- (void)request:(HyBidAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
    [self.moPubLeaderboard loadAd];
}
```

After making this request to MoPub, it will run its waterfall and if the line item targeted by our keywords gets chosen, the **`HyBidMoPubHeaderBiddingLeaderboardCustomEvent`** adapter will be called to render the ad.

***
**[<- Setup MoPub](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-MoPub)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Banner Ads](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/MoPub-Banner-Ads)**