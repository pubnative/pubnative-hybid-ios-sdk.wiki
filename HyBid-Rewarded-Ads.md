Rewarded Ads will be rendered using the **HyBid SDK**.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard

## Code sample
You can find a demo app with code samples for this type of integration [here](https://github.com/pubnative/hybid-ios-standalone-demo).

## Create and initialize a HyBidRewardedAd

1. Import **`HyBid`** into your class.

**Swift:**
```swift
import HyBid
```

**Objective-C:**
```objective-c
#import <HyBid/HyBid.h>
```

2. Create a **`HyBidRewardedAd `** property and initialize it by passing your **`Ad Zone ID`** and also your registered view controller as the **`rewardedAd`**'s delegate (**`HyBidRewardedAdDelegate`**).

**Swift:**
```swift
var rewardedAd : HyBidRewardedAd!
self.rewardedAd = HyBidRewardedAd(zoneID: <YOUR AD ZONE ID HERE>, andWith: self)
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) HyBidRewardedAd *rewardedAd;
self.rewardedAd = [[HyBidRewardedAd alloc] initWithZoneID:<YOUR AD ZONE ID HERE> andWithDelegate:self];
```

## Requesting and displaying the ad

1. Use the **`load`** method to request an Ad.

**Swift:**
```swift
self.rewardedAd.load()
```

**Objective-C:**
```objective-c
[self.rewardedAd load];
```

**Swift:**
```swift
extension ViewController : HyBidRewardedAdDelegate
{
    func rewardedDidLoad()
    {
        print("Rewarded Ad did load:")
        self.rewardedAd.show()

     // or alternatively you can show the rewarded ad from the specified view controller
       self.rewardedAd.show(from: viewController)
    }

    func rewardedDidFailWithError(_ error: Error!)
    {
        print("Rewarded Ad did fail with error: \(error.localizedDescription)")
    }
    
    func rewardedDidTrackClick()
    {
        print("Rewarded Ad did track click:")
    }
    
    func rewardedDidTrackImpression()
    {
        print("Rewarded Ad did track impression:")
    }
    
    func rewardedDidDismiss()
    {
        print("Rewarded Ad did dismiss:")
    }

    func onReward()
    {
        print("Rewarded.")
    }
}
```

**Objective-C:**
```objective-c
#pragma mark - HyBidRewardedAdDelegate

- (void)rewardedDidLoad
{
    NSLog(@"Rewarded Ad did load");
    [self.rewardedAd show];

// or alternatively you can show the rewarded ad from the specified view controller
    [self.rewardedAd showFromViewController:viewController];
}

- (void)rewardedDidFailWithError:(NSError *)error
{
    NSLog(@"Rewarded Ad did fail with error: %@",error.localizedDescription);
}

- (void)rewardedDidTrackClick
{
    NSLog(@"Rewarded Ad did track click");
}

- (void)rewardedDidTrackImpression
{
    NSLog(@"Rewarded Ad did track impression");
}

- (void)rewardedDidDismiss
{
    NSLog(@"Rewarded Ad did dismiss");
}

- (void)onReward
{
    NSLog(@"Rewarded.");
}
```

> _If you don't want to show the ad right away after being loaded, you can use the **`isReady`** property that returns a `BOOL` stating if the ad has been loaded and is ready to be displayed._

Once the ad is loaded successfully from the server, the **`HyBidRewardedAd`** will render it and notify when it's ready via the **`rewardedDidLoad`** callback. Any error during fetch or rendering will be received via the **`rewardedDidFailWithError`** callback.

**`rewardedDidTrackClick`**, **`rewardedDidTrackImpression`** **`rewardedDidDismiss`** and just notify of clicks, impressions and dismissal of the Rewarded Ad. No code needs to be added there. Use those callbacks in case you want to hide the ad after click or some similar use case.

***
**[<- Interstitial Ads](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/HyBid-Interstitial-Ads)**