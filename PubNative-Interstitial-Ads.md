Interstitial Ads will be rendered using the **PubNative Lite SDK**.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard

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

## Render The Ad

After the ad is successfully received from PubNative, it should be rendered using a **PNLiteInterstitialPresenter**.

1. Declare a **`PNLiteInterstitialPresenter *interstitialPresenter`** and a **`PNLiteInterstitialPresenterFactory *interstitalPresenterFactory`** property.

**Swift:**
```swift
var interstitialPresenter =  PNLiteInterstitialPresenter()
var interstitalPresenterFactory =  PNLiteInterstitialPresenterFactory()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) PNLiteInterstitialPresenter *interstitialPresenter;
@property (nonatomic, strong) PNLiteInterstitialPresenterFactory *interstitalPresenterFactory;
```

2. Use the **interstitialPresenter** to render the ad once it's received.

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

        if (request == self.interstitialAdRequest) {
            self.interstitialPresenter = self.interstitalPresenterFactory.createInterstitalPresenter(with: ad, with: self)
            if(self.interstitialPresenter == nil) {
                print("PubNativeLite - Error: Could not create valid interstitial presenter")
                return;
            } else {
                self.interstitialPresenter.load()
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
   if (request == self.interstitialAdRequest) {
        self.interstitalPresenterFactory = [[PNLiteInterstitialPresenterFactory alloc] init];
        self.interstitialPresenter = [self.interstitalPresenterFactory createInterstitalPresenterWithAd:ad withDelegate:self];
        if (self.interstitialPresenter == nil) {
            NSLog(@"PubNativeLite - Error: Could not create valid interstitial presenter");
            return;
        } else {
            [self.interstitialPresenter load];
        }
    }
}

- (void)request:(PNLiteAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
}
```

3. Use the **interstitialPresenter** to show the ad.

**Swift:**
```swift
extension ViewController : PNLiteInterstitialPresenterDelegate
{
    func interstitialPresenterDidLoad(_ interstitialPresenter: PNLiteInterstitialPresenter!)
    {
        print("Interstitial Presenter\(interstitialPresenter) did load:")
        self.interstitialPresenter.show()
    }
    
    func interstitialPresenterDidShow(_ interstitialPresenter: PNLiteInterstitialPresenter!)
    {
        print("Interstitial Presenter\(interstitialPresenter) did show:")
    }
    
    func interstitialPresenterDidClick(_ interstitialPresenter: PNLiteInterstitialPresenter!)
    {
        print("Interstitial Presenter\(interstitialPresenter) did click:")
    }
    
    func interstitialPresenterDidDismiss(_ interstitialPresenter: PNLiteInterstitialPresenter!)
    {
        print("Interstitial Presenter\(interstitialPresenter) did dismiss:")
    }
    
    func interstitialPresenter(_ interstitialPresenter: PNLiteInterstitialPresenter!, didFailWithError error: Error!)
    {
        print("Interstitial Presenter\(interstitialPresenter) failed with error: \(error.localizedDescription)")
    }
}
```

**Objective-C:**
```objective-c

#pragma mark - PNLiteInterstitialPresenterDelegate

- (void)interstitialPresenterDidLoad:(PNLiteInterstitialPresenter *)interstitialPresenter
{
    NSLog(@"Interstitial Presenter %@ did load:",interstitialPresenter);
    [self.interstitialPresenter show];
}

- (void)interstitialPresenterDidShow:(PNLiteInterstitialPresenter *)interstitialPresenter
{
    NSLog(@"Interstitial Presenter %@ did show:",interstitialPresenter);
}

- (void)interstitialPresenterDidClick:(PNLiteInterstitialPresenter *)interstitialPresenter
{
    NSLog(@"Interstitial Presenter %@ did click:",interstitialPresenter);
}

- (void)interstitialPresenterDidDismiss:(PNLiteInterstitialPresenter *)interstitialPresenter
{
    NSLog(@"Interstitial Presenter %@ did dismiss:",interstitialPresenter);
}

- (void)interstitialPresenter:(PNLiteInterstitialPresenter *)interstitialPresenter didFailWithError:(NSError *)error
{
    NSLog(@"Interstitial Presenter %@ failed with error: %@",interstitialPresenter,error.localizedDescription);
}
```