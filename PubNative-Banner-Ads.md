Banner Ads will be rendered using the **PubNative Lite SDK**.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard

## Create Ad Container View

Create a UIView property for containing the banner. _(For the sake of simplicity, we use Interface Builder. You can also create your view elements programmatically.)_

**Swift:**
```swift
@IBOutlet weak var bannerContainer: UIView!
```

**Objective-C:**
```objective-c
@property (weak, nonatomic) IBOutlet UIView *bannerContainer;
```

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

2. Declare a **`PNLiteBannerAdRequest *bannerAdRequest`** property.

**Swift:**
```swift
var bannerAdRequest =  PNLiteBannerAdRequest()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) PNLiteBannerAdRequest *bannerAdRequest;
```

3. Instantiate the property that you have declared. After this, you can request an Ad by, passing your **`Ad Zone ID`** and also your registered view controller as the **`bannerAdRequest`**'s delegate (**`PNLiteAdRequestDelegate`**).

**Swift:**
```swift
self.bannerAdRequest.requestAd(with: self, withZoneID: <YOUR AD ZONE ID HERE>)
```

**Objective-C:**
```objective-c
self.bannerAdRequest = [[PNLiteBannerAdRequest alloc] init];
[self.bannerAdRequest requestAdWithDelegate:self withZoneID:<YOUR AD ZONE ID HERE>];
```

## Render The Ad

After the ad is successfully received from PubNative, it should be rendered using a **PNLiteBannerPresenter**.

1. Declare a **`PNLiteBannerPresenter *bannerPresenter`** and a **`PNLiteBannerPresenterFactory *bannerPresenterFactory`** property.

**Swift:**
```swift
var bannerPresenter =  PNLiteBannerPresenter()
var bannerPresenterFactory =  PNLiteBannerPresenterFactory()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) PNLiteBannerPresenter *bannerPresenter;
@property (nonatomic, strong) PNLiteBannerPresenterFactory *bannerPresenterFactory;
```

2. Use the **bannerPresenter** to render the ad once it's received.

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

        if (request == self.bannerAdRequest) {
            self.bannerPresenter = self.bannerPresenterFactory.createBannerPresenter(with: ad, with: self)
            if(self.bannerPresenter == nil) {
                print("PubNativeLite - Error: Could not create valid banner presenter")
                return;
            } else {
                self.bannerPresenter.load()
            }
       }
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
        self.bannerPresenterFactory = [[PNLiteBannerPresenterFactory alloc] init];
        self.bannerPresenter = [self.bannerPresenterFactory createBannerPresenterWithAd:ad withDelegate:self];
        if (self.bannerPresenter == nil) {
            NSLog(@"PubNativeLite - Error: Could not create valid banner presenter");
            return;
        } else {
            [self.bannerPresenter load];
        }
    }
}

- (void)request:(PNLiteAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
}
```

3. If you are showing ads repeatedly on the same container make sure to clear the **bannerContainer** before rendering every new ad.

**Swift:**
```swift
extension ViewController : PNLiteBannerPresenterDelegate
{
    func bannerPresenter(_ bannerPresenter: PNLiteBannerPresenter!, didLoadWithBanner banner: UIView!)
    {
        removeAllSubViewsFrom(self.bannerContainer)
        self.bannerContainer.addSubview(banner)
    }
    func bannerPresenter(_ bannerPresenter: PNLiteBannerPresenter!, didFailWithError error: Error!)
    {
        print("Banner Presenter\(bannerPresenter) failed with error: \(error.localizedDescription)")
    }
    
    func bannerPresenterDidClick(_ bannerPresenter: PNLiteBannerPresenter!)
    {
        print("Banner Presenter\(bannerPresenter) did click:")
    }
}
```

**Objective-C:**
```objective-c

#pragma mark - PNLiteBannerPresenterDelegate

- (void)bannerPresenter:(PNLiteBannerPresenter *)bannerPresenter didLoadWithBanner:(UIView *)banner
{
    [self removeAllSubViewsFrom:self.bannerContainer];
    [self.bannerContainer addSubview:banner];
}

- (void)bannerPresenter:(PNLiteBannerPresenter *)bannerPresenter didFailWithError:(NSError *)error
{
    NSLog(@"Banner Presenter %@ failed with error: %@",bannerPresenter,error.localizedDescription);
}

- (void)bannerPresenterDidClick:(PNLiteBannerPresenter *)bannerPresenter
{
    NSLog(@"Banner Presenter %@ did click:",bannerPresenter);
}
```

# Using PNLiteBannerAdView

## Create a PNLiteBannerAdView

1. Import **`PubnativeLite`** into your class.

**Swift:**
```swift
import PubnativeLite
```

**Objective-C:**
```objective-c
#import <PubnativeLite/PubnativeLite.h>
```

2. Create a **`PNLiteBannerAdView`** property and initialize it. _(For the sake of simplicity, we use Interface Builder. You can also create the **`PNLiteBannerAdView`** property programmatically.)_

**Swift:**
```swift
@IBOutlet weak var bannerAdView: PNLiteBannerAdView!
```

**Objective-C:**
```objective-c
@property (weak, nonatomic) IBOutlet PNLiteBannerAdView *bannerAdView;
```

## Requesting and displaying the ad

Use the **`load`** method to request an Ad by, passing your **`Ad Zone ID`** and also your registered view controller as the **`bannerAdView`**'s delegate (**`PNLiteAdViewDelegate`**).

**Swift:**
```swift
self.bannerAdView.load(withZoneID: <YOUR AD ZONE ID HERE>, andWith: self)
```

**Objective-C:**
```objective-c
[self.bannerAdView loadWithZoneID:<YOUR AD ZONE ID HERE> andWithDelegate:self];
```

**Swift:**
```swift
extension ViewController : PNLiteAdViewDelegate
{
    func adViewDidLoad()
    {
        print("Banner Ad View did load:")
    }
    
    func adViewDidFailWithError(_ error: Error!)
    {
        print("Banner Ad View did fail with error: \(error.localizedDescription)")
    }
    
    func adViewDidTrackClick()
    {
        print("Banner Ad View did track click:")
    }
    
    func adViewDidTrackImpression() 
    {
        print("Banner Ad View did load:")
    }
}
```

**Objective-C:**
```objective-c
#pragma mark - PNLiteAdViewDelegate

-(void)adViewDidLoad
{
    NSLog(@"Banner Ad View did load:");
}

- (void)adViewDidFailWithError:(NSError *)error
{
    NSLog(@"Banner Ad View did fail with error: %@",error.localizedDescription);
}

- (void)adViewDidTrackClick
{
    NSLog(@"Banner Ad View did track click:");
}

- (void)adViewDidTrackImpression
{
    NSLog(@"Banner Ad View did track impression:");
}
```

Once the ad is loaded successfully from the server, the **`PNLiteBannerAdView`** will render it and notify when it's ready via the **`adViewDidLoad`** callback. Any error during fetch or rendering will be received via the **`adViewDidFailWithError`** callback.

**`adViewDidTrackImpression`** and **`adViewDidTrackClick`** just notify of clicks and impressions. No code needs to be added there. Use those callbacks in case you want to hide the ad after click or some similar use case.

***
**[-> MRect Ads](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/PubNative-MRect-Ads)**