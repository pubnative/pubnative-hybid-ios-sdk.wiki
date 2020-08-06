- HyBid SDK now supports MoPub's **"Custom SDK Network Initialisation"**.

## How to use it?

1. The necessary files for this initialisation method are called `HyBidAdapterConfiguration.h` and `HyBidAdapterConfiguration.m` which are provided for you under `PubnativeLite/PubnativeLiteDemo/Adapters`. Just follow the same steps as if you are integrating adapters
1. Follow MoPub's documentation on [Initialize Custom Ad Networks](https://developers.mopub.com/publishers/ios/initialize/#initialize-custom-ad-networks).
2. Just provide this single line of code when you are configuring the `sdkConfig`

**Objective-C:**
```objective-c

//....
// Creating a MPMoPubConfiguration sdkConfig property 
//....

[sdkConfig setNetworkConfiguration:@{HyBidAdapterConfigurationAppTokenKey : appToken}
               forMediationAdapter:NSStringFromClass([HyBidAdapterConfiguration class])];
//....
// Setting other params on sdkConfig
//....

//....
// Calling MoPub's initializeSdkWithConfiguration: method 
//....

```