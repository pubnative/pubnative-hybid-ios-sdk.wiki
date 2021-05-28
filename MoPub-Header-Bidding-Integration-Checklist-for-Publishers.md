All the following points must have been checked out to confirm a successful integration:

## SDK Integration and Initialisation
- [ ] If you are integrating an earlier version of the SDK _(i.e: [`v:2.3.0`](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid-(Pre-v:2.3.0)) or earlier)_, make sure the necessary [Run Script](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid-(Pre-v:2.3.0)#install-hybid-sdk) is added properly to the project.
- [ ] Add [MoPub adapter](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/MoPub-Mediation#integrate-the-mopub-adapter) dependencies for HyBid SDK.
- [ ] Check in the [release notes](https://github.com/pubnative/mopub-hybid-adapters-ios/releases) that the MoPub adapter version **is compatible** with your app's MoPub SDK version.
- [ ] [Initialise the SDK](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid#initialise-sdk) and make sure **it finishes before making any ad requests**.
- [ ] Use the app token provided for the iOS integration. Note that **an iOS app token won't work on Android**.
- [ ] Disable [test mode](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid#test-mode) once the app **is ready to go to production**.
- [ ] Add [SKAdNetwork](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid#skadnetwork) support for apps that use **iOS 14 and above**.
- [ ] Setup the line items in MoPub's waterfall according to the [documentation](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-MoPub).
- [ ] Check that the **custom event names and params match** the ones in the [header bidding documentation](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-MoPub#create-order-and-line-items-in-mopub-dashboard).
- [ ] Create the targeting keywords starting on the floor price (base eCPM) set for each line item.
- [ ] Make sure that the **line items for HyBid adapter custom events are enabled**.

## Targeting (Has an impact on fill rate and bid prices)
- [ ] Enable the [COPPA flag](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid#coppa-compliance) **only if the app is intended for children**.
- [ ] Check the state of the GDPR or CCPA consent on your app. If you have any 3rd party IAB compliant Consent Management Platform (CMP), our SDK will pick up on the state of the consent string, therefore some data could be anonymised.

## Integration Troubleshooting
- [ ] No ad requests are made before the HyBid SDK has finished initialising.
- [ ] Use different [log levels](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid#logging) on the app to see any error messages in the Xcode debug console.
- [ ] Check on Charles Proxy that the MoPub SDK requests for the ad unit **contain the bid price in the targeting keywords**. The keywords follow the format **`pn_bid:PRICE`**.
- [ ] Check on Charles Proxy that the MoPub SDK responses for the ad unit **contain the custom event names** for HyBid adapters.
- [ ] Check in Xcode debug console that there are no error messages indicating that HyBid custom event classes can't be found.
- [ ] Check on Charles Proxy that the SDK requests are going out without errors. The URL looks like **api.pubnative.net**.
- [ ] Check in Xcode debug console that there are **requests going out to the HyBid API before the MoPub requests go out**.
- [ ] Make sure that you are making ad requests to HyBid using the **`AdRequest`** and passing the keywords right after in the request to MoPub.
- [ ] The targeting keywords for HyBid set in MoPub should cover all the possible price ranges. Using the [2 decimal precision](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/MoPub-Banner-Ads#request-ad-from-mopub) will reduce the amount of keywords needed.
- [ ] If you need to build your own keyword format you can follow [this guide](https://docs.google.com/document/d/1uSckeeYpohLEmanReLH3HGkLwIq-Ppz0sePiaGT8dZA/edit?usp=sharing).