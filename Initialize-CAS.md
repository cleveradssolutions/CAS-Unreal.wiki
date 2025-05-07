To display ads, you must initialize the Mobile Ads once, ideally at app launch.  

```cpp
#include "CASMobileAds.h"

UCASMobileAds::OnAdsInitialized.AddLambda([this](const FCASInitialConfig &Config) {
    if (Config.Error.IsEmpty()) {
        // Ads initialization completed
    } else {
        // Ads initialization failed with Config.Error
    }
    // The CAS SDK initializes if the error IsEmpty()
    FString InitErrorOrEmpty = Config.getError;
    FString UserCountryISO2OrEmpty = Config.CountryCode;
    
    // The user completes the consent flow
    ECASConsentFlowStatus ConsentFlowStatus = Config.ConsentFlowStatus; 
});

UCASMobileAds::InitializeMobileAds();
```
<img width="271" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/f21f80c2-7300-4211-8b4f-fea429bf8171">

The `OnAdsInitialized` event may be called with an error. In this case, the SDK will attempt to reinitialize and the listener will be called again until the error is resolved.

## Check initialized ads
You can also check whenever CAS was initialized. Use `IsInitializedAds` if you are unsure before using ad interfaces or want to do additional checks.
```cpp
UCASMobileAds::IsInitializedAds();
```

<img width="144" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/996180e1-58f8-4c0e-9f63-e95267403149">

## Retrieve the Version Number
To programmatically retrieve the SDK version number at runtime, the plugin provides the following method:
```cpp
UCASMobileAds::GetMobileAdsVersion();
```

<img width="178" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/b9c194e7-7b1a-4d2d-9bf1-7bd3d67322d3">

## (Optional) Trial ad-free interval
Set the time interval during which users can enjoy an ad-free experience while retaining access
to Rewarded Ads and App Open Ads formats. This interval is defined from the moment of the initial
app installation, in seconds. Within this interval, users enjoy privileged access to the
application's features without intrusive advertisements.

```cpp
int SecondsIn7Days = 604800;
UCASMobileAds::SetTrialAdFreeInterval(secondsIn7Days);
```
<img width="185" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/8a3b61d6-9eab-40ab-9688-4b6f9d77f183">


***
>  🔗 **Done! What’s Next?**  
>
> - Explore and configure [Targeting options](Targeting-options)
> - Follow the instructions below to Test the integration:
>   - [Enabling test ads](Enabling-test-ads)
> - Learn about [Privacy Regulations](Privacy-Regulations)