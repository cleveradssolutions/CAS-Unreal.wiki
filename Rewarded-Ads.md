> :zap: Before you start  
> Make sure you have correctly [Initialize Ads](Initialize-CAS). 
 
 Rewarded ads are ads that users have the option of interacting with in exchange for in-app rewards. 
## Load an Ad
Call manual load ad before each show if `Autoload Rewarded Ads` not checked.  
In Blueprints you can use Load node just for register Loaded/Failed events.
```cpp
UCASMobileAds::LoadRewardedAd();
```
<img width="234" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/f6c75b70-6af0-4308-a646-6be60ba7f096">

> [!NOTE]  
> The `Event Once` checkbox will fire the Loaded/Failed event only once. Otherwise, events can be triggered many times while the game world exists if `Autoload Ads` used.

## Ad Availability
You can ask for the ad availability directly by calling the following function:
```cpp
bool AdLoaded = UCASMobileAds::IsRewardedAdReady();
```
<img width="175" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/9489365c-b427-4975-abc5-2ad470c84e2a">

> [!IMPORTANT]  
> We don’t recommend waiting for `IsRewardedAdReady` to change each frame. This method call the native SDK and can affect the performance of your game.  
> Subscribe to the `OnRewardedAdLoaded` event instead.

## Ad events
To further customize the behavior of your ad, you can hook into a number of events in the ad's lifecycle: loading, opening, closing, and so on. Listen for these events by registering a delegate for the appropriate event, as shown below.

```cpp
// Called when user earned reward.
UCASMobileAds::OnRewardedAdEarnedReward.AddLambda([=](){
    UE_LOG(LogTemp, Log, TEXT("User Earned reward"));
});
// Called when ad ready to shown.
UCASMobileAds::OnRewardedAdLoaded.AddLambda([=](){
    UE_LOG(LogTemp, Log, TEXT("Rewarded loaded"));
});
// Called when ad failed to load with error.
UCASMobileAds::OnRewardedAdLoadFailed.AddLambda([=](ECASError Error){
    UE_LOG(LogTemp, Log, TEXT("Rewarded failed to load: %s"),
        UCASMobileAds::GetAdsErrorMessage(Error));
});
// Called when the ad shown.
UCASMobileAds::OnRewardedAdDisplayed.AddLambda([=](){
    UE_LOG(LogTemp, Log, TEXT("Rewarded displayed"));
});
// Called when the ad is failed to display.
UCASMobileAds::OnRewardedAdShowFailed.AddLambda([=](ECASError Error){
    UE_LOG(LogTemp, Log, TEXT("Rewarded failed to show: %s"),
        UCASMobileAds::GetAdsErrorMessage(Error));
});
// Called when the user clicks on the Ad.
UCASMobileAds::OnRewardedAdClicked.AddLambda([=](){
    UE_LOG(LogTemp, Log, TEXT("Rewarded clicked"));
});
// Called when the ad is closed.
UCASMobileAds::OnRewardedAdDismissed.AddLambda([=](){
    UE_LOG(LogTemp, Log, TEXT("Rewarded dismissed"));
});
```
> [!NOTE]  
> Ad events in Blueprints are registered in the Load and Show nodes. Each new Load/Show Ad node cancels previous node events.

## Show the Ad
Before displaying a rewarded ad to users, you must present the user with an explicit choice to view rewarded ad content in exchange for a reward. Rewarded ads must always be an opt-in experience.
```cpp
UCASMobileAds::ShowRewardedAd();
```
<img width="196" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/f556d773-3a05-4d93-ae67-eb535efabc01">

When you show a rewarded ad, you will subscribe to `OnRewardedAdEarnedReward` event to handle reward.
## Muted Ads Sounds
Sounds in Rewarded and Rewarded ads mute state. Disabled by default.  
```cpp
UCASMobileAds::SetAdsMuted(Mute);
```
<img width="134" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/04b168b5-76f3-41cb-a3de-8f11de858d77">

***
>  🔗 **Done! What’s Next?**  
>
> - Try another ad format:
>   - [Banner Ads](Banner-Ads)
>   - [MREC Ads](MREC-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
> - Read more about [Impression level data](Impression-Level-Data).