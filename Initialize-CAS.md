To display ads, you must initialize the Mobile Ads once, ideally at app launch.  

```cpp
#include "CASMobileAds.h"

UCASMobileAds::OnAdsInitialized.AddLambda([this](const FCASInitialConfig &Config) {
    if (Config.Error.IsEmpty()) {
        // Ads initialization completed
    } else {
        // Ads initialization failed with Config.Error
    }
});
UCASMobileAds::InitializeMobileAds();
```
<img width="271" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/f21f80c2-7300-4211-8b4f-fea429bf8171">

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

***
>  🔗 **Done! What’s Next?**  
>
> - Explore and configure [Targeting options](Targeting-options)
> - Follow the instructions below to Test the integration:
>   - [Enabling test ads](Enabling-test-ads)
>   - [Verify Integration](Verify-Integration)
> - Learn about [Privacy Regulations](Privacy-Regulations)