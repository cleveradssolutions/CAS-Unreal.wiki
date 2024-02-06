:zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-CAS).  

The Return Ads which is displayed once the user returns to your application after a certain period of time.  
To minimize the intrusiveness, short time periods are ignored.  
Return ads are disabled by default.

> [!IMPORTANT]  
> - The Ad on Return to App is a regular Interstitial Ad. 
> - Automatic display is only possible when using autoload Interstitial Ad. 
> - The Ad will be displayed only if the Interstitial Ad is currently loaded. After displaying the Interstitial Ad, it will be necessary to load a new advertisement.
> - The Ad will not be shown if the interval since the last closure of the Interstitial Ad has not elapsed.
### Ad events
To further customize the behavior of your ad, you can hook into a number of events in the ad's lifecycle: opening, closing, and so on. Listen for these events by registering a delegate for the appropriate event, as shown below.
```cpp
// Executed when the ad is displayed.
UCASMobileAds::OnReturnToAppAdDisplayed.AddLambda([=](){
    UE_LOG(LogTemp, Log, TEXT("Return to App Ad displayed"));
});
// Executed when the ad is failed to display.
UCASMobileAds::OnReturnToAppAdShowFailed.AddLambda([=](ECASError Error){
    UE_LOG(LogTemp, Log, TEXT("Return to App Ad failed to load: %s"),
        UCASMobileAds::GetAdsErrorMessage(Error));
});
// Executed when the user clicks on an Ad.
UCASMobileAds::OnReturnToAppAdClicked.AddLambda([=](){
    UE_LOG(LogTemp, Log, TEXT("Return to App Ad clicked"));
});
// Executed when the ad is closed.
UCASMobileAds::OnReturnToAppAdDismissed.AddLambda([=](){
    UE_LOG(LogTemp, Log, TEXT("Return to App Ad dismissed"));
});
```
> [!NOTE]  
> Ad events in Blueprints are registered in the Show node. Each new Show Ad node cancels previous node events.
### Enable the ad
If you want to enable the Return Ads, simply invoke the following method.
```cpp
UCASMobileAds::ShowAdOnReturnToApp();
```
<img width="202" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/8f222e0f-57d0-43bf-9909-8c7da2e603c8">

### Skip next return
You can call this method when you intentionally redirect the user to another application (for example Google Play) and do not want them to see ads when they return to your application.
```cpp
UCASMobileAds::SkipAdOnNextReturnToApp()
```
<img width="217" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/cb7a3801-bd59-4050-b94c-f2b3e9be0a33">

### Disable the ad
When you no longer want to show ads to users after they return to the app, invoke the following method.
```cpp
UCASMobileAds::DestroyReturnToAppAd();
```
<img width="192" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/714e3de2-8664-461c-b116-dd42c83049f7">

***
> 🔗 **Done! What’s Next?**  
> 
> - Try another ad format:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
