Leaderboard Ads will be rendered using the **HyBid SDK**.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard

## Create a HyBidLeaderboardAdView

1. Import **`HyBid`** into your class.

**Swift:**
```swift
import HyBid
```

**Objective-C:**
```objective-c
#import <HyBid/HyBid.h>
```

2. Create a **`HyBidLeaderboardAdView`** property and initialize it. _(For the sake of simplicity, we use Interface Builder. You can also create the **`HyBidLeaderboardAdView`** property programmatically.)_

**Swift:**
```swift
@IBOutlet weak var leaderboardAdView: HyBidLeaderboardAdView!
```

**Objective-C:**
```objective-c
@property (weak, nonatomic) IBOutlet HyBidLeaderboardAdView *leaderboardAdView;
```

## Requesting and displaying the ad

Use the **`load`** method to request an Ad by, passing your **`Ad Zone ID`** and also your registered view controller as the **`leaderboardAdView`**'s delegate (**`HyBidAdViewDelegate`**).

**Swift:**
```swift
self.leaderboardAdView.load(withZoneID: <YOUR AD ZONE ID HERE>, andWith: self)
```

**Objective-C:**
```objective-c
[self.leaderboardAdView loadWithZoneID:<YOUR AD ZONE ID HERE> andWithDelegate:self];
```

**Swift:**
```swift
extension ViewController : HyBidAdViewDelegate
{
    func adViewDidLoad(_ adView: HyBidAdView!)
    {
        print(“Leaderboard Ad View did load:")
    }
    
    func adView(_ adView: HyBidAdView!, didFailWithError error: Error!)
    {
        print("Leaderboard Ad View did fail with error: \(error.localizedDescription)")
    }
    
    func adViewDidTrackClick(_ adView: HyBidAdView!)
    {
        print("Leaderboard Ad View did track click:")
    }
    
    func adViewDidTrackImpression(_ adView: HyBidAdView!) 
    {
        print("Leaderboard Ad View did load:")
    }
}
```

**Objective-C:**
```objective-c
#pragma mark - HyBidAdViewDelegate

- (void)adViewDidLoad:(HyBidAdView *)adView
{
    NSLog(@"Leaderboard Ad View did load:");
}

- (void)adView:(HyBidAdView *)adView didFailWithError:(NSError *)error
{
    NSLog(@"Leaderboard Ad View did fail with error: %@",error.localizedDescription);
}

- (void)adViewDidTrackClick:(HyBidAdView *)adView
{
    NSLog(@"Leaderboard Ad View did track click:");
}

- (void)adViewDidTrackImpression:(HyBidAdView *)adView
{
    NSLog(@"Leaderboard Ad View did track impression:");
}
```

Once the ad is loaded successfully from the server, the **`HyBidLeaderboardAdView`** will render it and notify when it's ready via the **`adViewDidLoad`** callback. Any error during fetch or rendering will be received via the **`adViewDidFailWithError`** callback.

**`adViewDidTrackImpression`** and **`adViewDidTrackClick`** just notify of clicks and impressions. No code needs to be added there. Use those callbacks in case you want to hide the ad after click or some similar use case.

***
**[<- Native Ads](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/HyBid-Native-Ads)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Banner Ads](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/HyBid-Banner-Ads)**