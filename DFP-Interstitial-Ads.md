Interstitial Ads will be rendered using **DFPInterstitial** through the **`PNLiteDFPInterstitialCustomEvent`** adapter.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard
* **`DFP Ad Unit ID`** for the **Ad Placement** that you want to request.

## Create a DFPInterstitial

1. Declare a **`DFPInterstitial *dfpInterstitial`** property.

**Swift:**
```swift
var dfpInterstitial: DFPInterstitial!
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) DFPInterstitial *dfpInterstitial;
```

2. Instantiate the property that you have declared, passing in your **`DFP Ad Unit ID`**.

**Swift:**
```swift
self.dfpInterstitial = DFPInterstitial(adUnitID: <YOUR DFP AD UNIT ID HERE>)
```

**Objective-C:**
```objective-c
self.dfpInterstitial = [[DFPInterstitial alloc] initWithAdUnitID:<YOUR DFP AD UNIT ID HERE>];
```

3. Register your view controller as the **`dfpInterstitial`**'s delegate (**`GADInterstitialDelegate`**).

**Swift:**
```swift
self.dfpInterstitial.delegate = self
```

**Objective-C:**
```objective-c
self.dfpInterstitial.delegate = self;
```

For more information about DFP Interstitial integration, you can refer to the [DFP Guide](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/interstitial) as well.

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

2. Declare a **`PNLiteInterstitialAdRequest *interstitialAdRequest`** property.

**Swift:**
```swift
var interstitialAdRequest =  PNLiteInterstitialAdRequest()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) PNLiteInterstitialAdRequest *interstitialAdRequest;
```

3. Instantiate the property that you have declared. After this, you can request an Ad by, passing your **`Ad Zone ID`** and also your registered view controller as the **`interstitialAdRequest`**'s delegate (**`PNLiteAdRequestDelegate`**).

**Swift:**
```swift
self.interstitialAdRequest.requestAd(with: self, withZoneID: <YOUR AD ZONE ID HERE>)
```

**Objective-C:**
```objective-c
self.interstitialAdRequest = [[PNLiteInterstitialAdRequest alloc] init];
[self.interstitialAdRequest requestAdWithDelegate:self withZoneID:<YOUR AD ZONE ID HERE>];
```

## Request Ad from DFP

After the ad is successfully received from PubNative, the request should be made to DFP with some parameters that will help the ad be chosen properly in the DFP waterfall.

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
        let request = DFPRequest()
        request.customTargeting = PNLitePrebidUtils.createPrebidKeywordsDictionary(with: ad, withZoneID: <YOUR AD ZONE ID HERE>)
        self.dfpInterstitial.load(request)
    }
    
    func request(_ request: PNLiteAdRequest!, didFailWithError error: Error!)
    {
        print("Request\(request) failed with error: \(error.localizedDescription)")  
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
    
    if (request == self.interstitialAdRequest) {
        DFPRequest *request = [DFPRequest request];
        request.customTargeting = [PNLitePrebidUtils createPrebidKeywordsDictionaryWithAd:ad withZoneID:<YOUR AD ZONE ID HERE>];
        [self.dfpInterstitial loadRequest:request];
    }
}

- (void)request:(PNLiteAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
}
```

After making this request to DFP, it will run its waterfall and if the line item targeted by our keywords gets chosen, the **`PNLiteDFPInterstitialCustomEvent`** adapter will be called to render the ad.

If the ad is ready to be shown, call **`presentFromRootViewController:`** on the interstitial, passing in your view controller.

**Swift:**
```swift
extension ViewController : GADInterstitialDelegate
{
    func interstitialDidReceiveAd(_ interstitial: MPInterstitialAdController!)
    {
       if (self.dfpInterstitial.isReady) {
            self.dfpInterstitial.present(fromRootViewController: self)
       } else {
           print("Ad wasn't ready")
       }
    }
}
```

**Objective-C:**
```objective-c
#pragma mark - GADInterstitialDelegate

- (void)interstitialDidReceiveAd:(GADInterstitial *)ad
{
    NSLog(@"interstitialDidReceiveAd");
    if (self.dfpInterstitial.isReady) {
        [self.dfpInterstitial presentFromRootViewController:self];
    } else {
        NSLog(@"Ad wasn't ready");
    }
}
```
***
**[<- MRect Ads](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/DFP-MRect-Ads)**