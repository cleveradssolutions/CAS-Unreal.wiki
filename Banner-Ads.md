Banner ad units display rectangular ads that occupy a portion of an app's layout. They can refresh automatically after a set period of time. This means users view a new ad at regular intervals, even if they stay on the same screen in your app. They're also the simplest ad format to implement.


```mermaid
flowchart TD

A[Autoload] -->|auto| L((Load))
RI[RefreshInterval] -->|delay| L
L -->|success| R([OnAdLoaded])
L -->|fail| F([OnAdFailed])
F -->|delay| A
R --> RL[IsAdReady]
S((Show)) --> RL
RL --> C([OnAdClicked])
RL -->|success| I([OnAdsImpression])
RL -->|fail| A
I --> RI
```


## Ad size
| Size in dp (WxH) |   Description   |    Availability    | ECASBannerSize |
| :--------------: | :-------------: | :----------------: | :------------: |
|      320x50      | Standard Banner | Phones and Tablets |     Banner     |
|      728x90      | IAB Leaderboard |      Tablets       |  Leaderboard   |
|     Adaptive     | Adaptive banner | Phones and Tablets |    Adaptive    |
| 320x50 or 728x90 |  Smart Banner   | Phones and Tablets |  SmartBanner   |

Typically, Smart Banners on phones have a `Banner` size. Or on tablets a `Leaderboard` size.

### Adaptive banners 
Adaptive banners are the next generation of responsive ads, maximizing performance by optimizing ad size for each device.  
To pick the best ad size, adaptive banners use fixed aspect ratios instead of fixed heights. This results in banner ads that occupy a more consistent portion of the screen across devices and provide opportunities for improved performance.

When implementing adaptive banners in your app, keep the following points in mind:
- The adaptive banner sizes are designed to work best when using the full available width. In most cases, this will be the full width of the screen of the device in use. Be sure to take into account applicable safe areas.
- After changing the screen orientation, the banner width automatically changes to the current screen width. This will destroy the current ad content and initiate the load of new one.
- The height is never larger than the lesser of 15% of the device's height or 90 density independent pixels and never smaller than 50 density independent pixels.
- The width cannot be less than 300 density independent pixels.  

## Load an Ad
Call manual load ad before each show if `Autoload Banner Ads` not checked.  
In Blueprints you can use Load node just for register Loaded/Failed events.
```cpp
UCASMobileAds::LoadBannerAd(ECASBannerSize::Banner);
```
<img width="240" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/6915a6fb-41d4-432f-ae44-dee25b12e293">

> [!NOTE]  
> The `Event Once` checkbox will fire the Loaded/Failed event only once. if `Autoload Ads` used, events can be triggered many times while the game world exists.

### Autoload mode
If enabled, the ad will automatically load new content when the current ad is dismissed or completed. Additionally, it will automatically retry loading the ad if an error occurs during the loading process.  

```cpp
UCASMobileAds::SetAutoloadBannerAd(true);
```

<img width="221" alt="Image" src="https://github.com/user-attachments/assets/aae0b826-2221-4160-bb35-8feb631f52f5" />

You should call `LoadBannerAd()` once to create Ad Instance.

By default, autoloading is defined in the `Project Settings -> Plugins -> CAS.AI Config -> Autoload Banner Ads`.

## Display the Ad
When you are ready to show the ad on the screen, just call the following method:
```cpp
UCASMobileAds::ShowBannerAd();
```
When you need to hide the ad from the user, just call the following method:
```cpp
UCASMobileAds::HideBannerAd();
```
<img width="310" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/e40a7389-3b2b-4956-b849-c97254b3311c">

> [!NOTE]  
> You can change the banner's activity even if it is not ready to be shown yet. When the ad is ready, banner will shown automatically.

## Ad events
To further customize the behavior of your ad, you can hook into a number of events in the ad's lifecycle: loading, opening, closing, and so on. Listen for these events by registering a delegate for the appropriate event, as shown below.

```cpp
// Called when the ad loaded and ready to present.
UCASMobileAds::OnBannerAdLoaded.AddLambda([=](){
    UE_LOG(LogTemp, Log, TEXT("Banner loaded"));
});
// Сalled when an error occurred with the ad.
UCASMobileAds::OnBannerAdFailed.AddLambda([=](ECASError Error){
    UE_LOG(LogTemp, Log, TEXT("Banner failed to load: %s"),
        UCASMobileAds::GetAdsErrorMessage(Error));
});
// Called when the user clicks on the Ad.
UCASMobileAds::OnBannerAdClicked.AddLambda([=](){
    UE_LOG(LogTemp, Log, TEXT("Banner clicked"));
});
```
> [!NOTE]  
> Ad events in Blueprints are registered in the Load nodes. Each new Load Ad node cancels previous node events.

## Ad position
The position where the banner ad should be placed. The `ECASPosition` enum lists the valid ad position values.  
By default, the banner ad is centered at the bottom.  
Changing the position of a banner ad **does not destroy** the current banner or load a new one.  

Change the banner position on screen using the following method:
```cpp
UCASMobileAds::SetBannerAdPosition(ECASPosition::TopCenter);
```
<img width="255" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/b4f795bc-1c95-472e-8a72-c96198e7170a">

## Ad Refresh rate
An ad unit’s automatic refresh rate (in seconds) determines how often a new ad request is generated for that ad unit.  
We recommended using refresh rate 30 seconds. However, you can choose any value you want. Or set 0 to disable automatic refresh ads.

Change the banner automatic refresh rate using the following method:
```cpp
UCASMobileAds::SetBannerAdRefreshInterval(RefreshIntervalInSeconds);
```
<img width="217" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/b5f9a661-f05a-416f-a58f-7e38d3c1d8e9">

> [!NOTE]  
> - Ad requests should not be made when the device screen is turned off.  
> - The `setAutoloadBannerAd()` has no effect on refreshing the banner ad.

## Release ad resource
Destroys the ad content and releases any associated resources when the ad is no longer needed to clean up resources and prevent memory leaks.

```cpp
UCASMobileAds::DestroyBannerAd();
```
<img width="147" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/4c1d30b2-b302-4611-aaca-5e532ab4c6c5">

Call `LoadBannerAd` to load new ad and restore autoload mode if used.

## Ad Availability
You can ask for the ad availability directly by calling the following function:
```cpp
bool BannerLoaded = UCASMobileAds::IsBannerAdReady();
```
<img width="159" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/ea9bdc40-9c69-4a6f-9581-7b4034bd3791">

> [!IMPORTANT]  
> We don’t recommend waiting for `IsBannerAdReady` to change each frame. This property call the native SDK and can affect the performance of your game. Subscribe to the `OnBannerAdLoaded` event instead.


***
>  🔗 **Done! What’s Next?**  
>
> - Try another ad format:
>   - [MREC Ads](MREC-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
> - Read more about [Impression level data](Impression-Level-Data).
