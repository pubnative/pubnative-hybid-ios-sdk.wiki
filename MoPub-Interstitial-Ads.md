Interstitial Ads will be rendered using **MPInterstitialAdController** through the **`HyBidMoPubHeaderBiddingInterstitialCustomEvent`** adapter.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard
* **`MoPub Ad Unit ID`** for the **Ad Placement** that you want to request.

## Demo App
You can find a demo app with code samples for this type of integration [here](https://github.com/pubnative/hybid-ios-mopub-header-bidding-demo).

## Create MoPub Interstitial

1. Declare a **`MPInterstitialAdController *moPubInterstitial`** property.

**Swift:**
```swift
var moPubInterstitial = MPInterstitialAdController()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) MPInterstitialAdController *moPubInterstitial;
```

2. Instantiate the property that you have declared, passing in your **`MoPub Ad Unit ID`**.

**Swift:**
```swift
self.moPubInterstitial = MPInterstitialAdController.init(forAdUnitId: "<YOUR MoPUB AD UNIT ID HERE>")
```

**Objective-C:**
```objective-c
self.moPubInterstitial = [MPInterstitialAdController interstitialAdControllerForAdUnitId:@"<YOUR MoPUB AD UNIT ID HERE>"];
```

3. Register your view controller as the **`moPubInterstitial`**'s delegate (**`MPInterstitialAdControllerDelegate`**).

**Swift:**
```swift
self.moPubInterstitial.delegate = self
```

**Objective-C:**
```objective-c
self.moPubInterstitial.delegate = self;
```

For more information about MoPub Interstitial integration, you can refer to the [MoPub Documentation](https://developers.mopub.com/docs/ios/interstitial/) as well.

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

2. Declare a **`HyBidInterstitialAdRequest *interstitialAdRequest`** property.

**Swift:**
```swift
var interstitialAdRequest =  HyBidInterstitialAdRequest()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) HyBidInterstitialAdRequest *interstitialAdRequest;
```

3. Instantiate the property that you have declared. After this, you can request an Ad by, passing your **`Ad Zone ID`** and also your registered view controller as the **`interstitialAdRequest`**'s delegate (**`HyBidAdRequestDelegate`**).

**Swift:**
```swift
self.interstitialAdRequest.requestAd(with: self, withZoneID: <YOUR AD ZONE ID HERE>)
```

**Objective-C:**
```objective-c
self.interstitialAdRequest = [[HyBidInterstitialAdRequest alloc] init];
[self.interstitialAdRequest requestAdWithDelegate:self withZoneID:<YOUR AD ZONE ID HERE>];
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
    if (request == interstitialAdRequest) {
        self.moPubInterstitial.keywords = HyBidHeaderBiddingUtils.createHeaderBiddingKeywordsString(with: ad, with: TWO_DECIMAL_PLACES)
        self.moPubInterstitial.loadAd()
        }
    }
    
    func request(_ request: HyBidAdRequest!, didFailWithError error: Error!)
    {
        print("Request\(request) failed with error: \(error.localizedDescription)")
        self.moPubInterstitial.loadAd()  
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

     if (request == self.interstitialAdRequest) {
    [self.moPubInterstitial setKeywords:[HyBidHeaderBiddingUtils createHeaderBiddingKeywordsStringWithAd:ad withKeywordMode:TWO_DECIMAL_PLACES]];
    [self.moPubInterstitial loadAd];
    }
}

- (void)request:(HyBidAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
    [self.moPubInterstitial loadAd];
}
```

After making this request to MoPub, it will run its waterfall and if the line item targeted by our keywords gets chosen, the **`HyBidMoPubHeaderBiddingInterstitialCustomEvent`** adapter will be called to render the ad.

If the ad is ready to be shown, call **`showFromViewController:`** on the interstitial, passing in your view controller.

**Swift:**
```swift
extension ViewController : MPInterstitialAdControllerDelegate
{
    func interstitialDidLoadAd(_ interstitial: MPInterstitialAdController!)
    {
        self.moPubInterstitial.show(from: self)
    }
}
```

**Objective-C:**
```objective-c
#pragma mark - MPInterstitialAdControllerDelegate

- (void)interstitialDidLoadAd:(MPInterstitialAdController *)interstitial
{
    NSLog(@"interstitialDidLoadAd");
    [self.moPubInterstitial showFromViewController:self];
}
```
***
**[<- MRect Ads](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/MoPub-MRect-Ads)**