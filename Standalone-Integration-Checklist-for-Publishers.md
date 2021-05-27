All the following points must have been checked out to confirm a successful integration:

## SDK Integration and Initialisation
- [ ] If you are integrating an earlier version of the SDK _(i.e: [`v:2.3.0`](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid-(Pre-v:2.3.0)#install-hybid-sdk) or earlier)_, make sure the necessary [Run Script](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid-(Pre-v:2.3.0)#install-hybid-sdk) is added properly to the project.
- [ ] [Initialise the SDK](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid#initialise-sdk) and make sure **it finishes before making any ad requests**.
- [ ] Use the app token provided for the iOS integration. Note that **an iOS app token won't work on Android**.
- [ ] Disable [test mode](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid#test-mode) once the app **is ready to go to production**.
- [ ] Add [SKAdNetwork](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid#skadnetwork) support for apps that use **iOS 14 and above**.

## Targeting (Has an impact on fill rate and bid prices)
- [ ] Enable the [COPPA flag](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid#coppa-compliance) **only if the app is intended for children**.
- [ ] Check the state of the GDPR or CCPA consent on your app. If you have any 3rd party IAB compliant Consent Management Platform (CMP), our SDK will pick up on the state of the consent string, therefore some data could be anonymised.

## Integration Troubleshooting
- [ ] No ad views, interstitial or rewarded ads are created before the HyBid SDK has finished initialising.
- [ ] No ad requests are made before the HyBid SDK has finished initialising.
- [ ] Use different [log levels](https://github.com/pubnative/pubnative-hybid-ios-sdk/wiki/Setup-HyBid#logging) on the app to see any error messages in the Xcode debug console.
- [ ] Check on Charles Proxy that the SDK requests are going out without errors. The URL looks like **api.pubnative.net**.