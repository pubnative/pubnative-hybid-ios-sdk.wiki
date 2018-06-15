MRect Ads will be rendered using the **PubNative Lite SDK**.

## Requirements

* **`Ad Zone ID`** from the PubNative Publisher Dashboard

## Create Ad Container View

Create a UIView property for containing the mRect. _(For the sake of simplicity, we use Interface Builder. You can also create your view elements programmatically.)_

**Swift:**
```swift
@IBOutlet weak var mRectContainer: UIView!
```

**Objective-C:**
```objective-c
@property (weak, nonatomic) IBOutlet UIView *mRectContainer;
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

## Render The Ad

After the ad is successfully received from PubNative, it should be rendered using a **PNLiteMRectPresenter**.

1. Declare a **`PNLiteMRectPresenter *mRectPresenter`** and a **`PNLiteMRectPresenterFactory *mRectPresenterFactory`** property.

**Swift:**
```swift
var mRectPresenter =  PNLiteMRectPresenter()
var mRectPresenterFactory =  PNLiteMRectPresenterFactory()
```

**Objective-C:**
```objective-c
@property (nonatomic, strong) PNLiteMRectPresenter *mRectPresenter;
@property (nonatomic, strong) PNLiteMRectPresenterFactory *mRectPresenterFactory;
```

2. Use the **mRectPresenter** to render the ad once it's received.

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

        if (request == self.mRectAdRequest) {
            self.mRectPresenter = self.mRectPresenterFactory.createMRectPresenter(with: ad, with: self)
            if(self.mRectPresenter == nil) {
                print("PubNativeLite - Error: Could not create valid mRect presenter")
                return;
            } else {
                self.mRectPresenter.load()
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
    
        if (request == mRectAdRequest) {
        self.mRectPresenterFactory = [[PNLiteMRectPresenterFactory alloc] init];
        self.mRectPresenter = [self.mRectPresenterFactory createMRectPresenterWithAd:ad withDelegate:self];
        if (self.mRectPresenter == nil) {
            NSLog(@"PubNativeLite - Error: Could not create valid mRect presenter");
            return;
        } else {
            [self.mRectPresenter load];
        }
    }
}

- (void)request:(PNLiteAdRequest *)request didFailWithError:(NSError *)error
{
    NSLog(@"Request %@ failed with error: %@",request,error.localizedDescription);
}
```

3. If you are showing ads repeatedly on the same container make sure to clear the **mRectContainer** before rendering every new ad.

**Swift:**
```swift
extension ViewController : PNLiteMRectPresenterDelegate
{
    func mRectPresenter(_ mRectPresenter: PNLiteMRectPresenter!, didLoadWithMRect mRect: UIView!)
    {
        removeAllSubViewsFrom(self.mRectContainer)
        self.mRectContainer.addSubview(mRect)
    }
    
    func mRectPresenter(_ mRectPresenter: PNLiteMRectPresenter!, didFailWithError error: Error!)
    {
        print("MRect Presenter\(mRectPresenter) failed with error: \(error.localizedDescription)")
    }

    func mRectPresenterDidClick(_ mRectPresenter: PNLiteMRectPresenter!)
    {
        print("MRect Presenter\(mRectPresenter) did click:")
    }
}
```

**Objective-C:**
```objective-c

#pragma mark - PNLiteMRectPresenterDelegate

- (void)mRectPresenter:(PNLiteMRectPresenter *)mRectPresenter didLoadWithMRect:(UIView *)mRect
{
    [self removeAllSubViewsFrom:self.mRectContainer];
    [self.mRectContainer addSubview:mRect];
}

- (void)mRectPresenter:(PNLiteMRectPresenter *)mRectPresenter didFailWithError:(NSError *)error
{
    NSLog(@"MRect Presenter %@ failed with error: %@",mRectPresenter,error.localizedDescription);
}

- (void)mRectPresenterDidClick:(PNLiteMRectPresenter *)mRectPresenter
{
    NSLog(@"MRect Presenter %@ did click:",mRectPresenter);
}
```

# Using PNLiteMRectAdView

## Create a PNLiteMRectAdView

1. Import **`PubnativeLite`** into your class.

**Swift:**
```swift
import PubnativeLite
```

**Objective-C:**
```objective-c
#import <PubnativeLite/PubnativeLite.h>
```

2. Create a **`PNLiteMRectAdView`** property and initialize it. _(For the sake of simplicity, we use Interface Builder. You can also create the **`PNLiteMRectAdView`** property programmatically.)_

**Swift:**
```swift
@IBOutlet weak var mRectAdView: PNLiteMRectAdView!
```

**Objective-C:**
```objective-c
@property (weak, nonatomic) IBOutlet PNLiteMRectAdView *mRectAdView;
```

## Requesting and displaying the ad

Use the **`load`** method to request an Ad by, passing your **`Ad Zone ID`** and also your registered view controller as the **`mRectAdView`**'s delegate (**`PNLiteAdViewDelegate`**).

**Swift:**
```swift
self.mRectAdView.load(withZoneID: <YOUR AD ZONE ID HERE>, andWith: self)
```

**Objective-C:**
```objective-c
[self.mRectAdView loadWithZoneID:<YOUR AD ZONE ID HERE> andWithDelegate:self];
```

**Swift:**
```swift
extension ViewController : PNLiteAdViewDelegate
{
    func adViewDidLoad()
    {
        print("MRect Ad View did load:")
    }
    
    func adViewDidFailWithError(_ error: Error!)
    {
        print("MRect Ad View did fail with error: \(error.localizedDescription)")
    }
    
    func adViewDidTrackClick()
    {
        print("MRect Ad View did track click:")
    }
    
    func adViewDidTrackImpression() 
    {
        print("MRect Ad View did load:")
    }
}
```

**Objective-C:**
```objective-c
#pragma mark - PNLiteAdViewDelegate

-(void)adViewDidLoad
{
    NSLog(@"MRect Ad View did load:");
}

- (void)adViewDidFailWithError:(NSError *)error
{
    NSLog(@"MRect Ad View did fail with error: %@",error.localizedDescription);
}

- (void)adViewDidTrackClick
{
    NSLog(@"MRect Ad View did track click:");
}

- (void)adViewDidTrackImpression
{
    NSLog(@"MRect Ad View did track impression:");
}
```

Once the ad is loaded successfully from the server, the **`PNLiteMRectAdView`** will render it and notify when it's ready via the **`adViewDidLoad`** callback. Any error during fetch or rendering will be received via the **`adViewDidFailWithError`** callback.

**`adViewDidTrackImpression`** and **`adViewDidTrackClick`** just notify of clicks and impressions. No code needs to be added there. Use those callbacks in case you want to hide the ad after click or some similar use case.

***
**[-> Interstitial Ads](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/PubNative-Interstitial-Ads)**