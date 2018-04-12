MRect Ads will be rendered using **DFPBannerView** through the **`PNLiteDFPMRectCustomEvent`** adapter.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard
* **`DFP Ad Unit ID`** for the **Ad Placement** that you want to request.

## Create a DFPBannerView

1. Declare a **`DFPBannerView *dfpMrect`** property.

**Swift:**
```swift
var dfpMrect: DFPBannerView!
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) DFPBannerView *dfpMrect;
```

2. Instantiate the property that you have declared, and also set your **`DFP Ad Unit ID`**.

**Swift:**
```swift
self.dfpMrect = DFPBannerView(adSize: kGADAdSizeMediumRectangle)
self.dfpMrect.adUnitID = <YOUR DFP AD UNIT ID HERE>
```

**Objective-C:**
```objective-c
self.dfpMrect = [[DFPBannerView alloc] initWithAdSize:kGADAdSizeMediumRectangle];
self.dfpMrect.adUnitID = <YOUR DFP AD UNIT ID HERE>;
```

3. Register your view controller as the **`dfpMrect`**'s delegate (**`GADBannerViewDelegate`**).

**Swift:**
```swift
self.dfpMrect.delegate = self
```

**Objective-C:**
```objective-c
self.dfpMrect.delegate = self;
```

4. Register your view controller as the **`dfpMrect`**'s `rootViewController`.

**Swift:**
```swift
self.dfpMrect.rootViewController = self
```

**Objective-C:**
```objective-c
self.dfpMrect.rootViewController = self;
```

For more information about DFP MRect integration, you can refer to the [DFP Guide](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/banner) as well.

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

2. Declare a **`PNLiteMRectAdRequest *mRectAdRequest`** property.

**Swift:**
```swift
var mRectAdRequest =  PNLiteMRectAdRequest()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) PNLiteMRectAdRequest *mRectAdRequest;
```

3. Instantiate the property that you have declared. After this, you can request an Ad by, passing your **`Ad Zone ID`** and also your registered view controller as the **`mRectAdRequest`**'s delegate (**`PNLiteAdRequestDelegate`**).

**Swift:**
```swift
self.mRectAdRequest.requestAd(with: self, withZoneID: <YOUR AD ZONE ID HERE>)
```

**Objective-C:**
```objective-c
self.mRectAdRequest = [[PNLiteMRectAdRequest alloc] init];
[self.mRectAdRequest requestAdWithDelegate:self withZoneID:<YOUR AD ZONE ID HERE>];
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
        self.dfpMrect.load(request)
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
    
    if (request == self.bannerAdRequest) {
        DFPRequest *request = [DFPRequest request];
        request.customTargeting = [PNLitePrebidUtils createPrebidKeywordsDictionaryWithAd:ad withZoneID:<YOUR AD ZONE ID HERE>];
        [self.dfpMrect loadRequest:request];
    }
}

- (void)request:(PNLiteAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
}
```

After making this request to DFP, it will run its waterfall and if the line item targeted by our keywords gets chosen, the **`PNLiteDFPBannerCustomEvent`** adapter will be called to render the ad.

***
**[<- Banner Ads](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/DFP-Banner-Ads)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Interstitial Ads](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/DFP-Interstitial-Ads)**