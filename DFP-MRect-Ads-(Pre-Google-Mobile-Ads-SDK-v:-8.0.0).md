MRect Ads will be rendered using **DFPBannerView** through the **`HyBidDFPHeaderBiddingMRectCustomEvent`** adapter.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard
* **`DFP Ad Unit ID`** for the **Ad Placement** that you want to request.

## Demo App
You can find a demo app with code samples for this type of integration [here](https://github.com/pubnative/hybid-ios-gam-header-bidding-demo).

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
        self.dfpMrect.load(request)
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
        DFPRequest *request = [DFPRequest request];
        request.customTargeting = [HyBidHeaderBiddingUtils createHeaderBiddingKeywordsDictionaryWithAd:ad withKeywordMode:TWO_DECIMAL_PLACES];
        [self.dfpMrect loadRequest:request];
    }
}

- (void)request:(HyBidAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
}
```

After making this request to DFP, it will run its waterfall and if the line item targeted by our keywords gets chosen, the **`HyBidDFPHeaderBiddingMRectCustomEvent`** adapter will be called to render the ad.

***
**[<- Banner Ads (Pre Google Mobile Ads SDK v: 8.0.0)](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/DFP-Banner-Ads-(Pre-Google-Mobile-Ads-SDK-v:-8.0.0))&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Interstitial Ads (Pre Google Mobile Ads SDK v: 8.0.0)](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/DFP-Interstitial-Ads-(Pre-Google-Mobile-Ads-SDK-v:-8.0.0))**