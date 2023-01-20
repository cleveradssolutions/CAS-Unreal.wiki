Interstitial ads are full-screen ads that cover the interface of their host app. They're typically displayed at natural transition points in the flow of an app, such as during the pause between levels in a game. When an app shows an interstitial ad, the user has the choice to either tap on the ad and continue to its destination or close it and return to the app.

## Show Rewarded ad

In order to show interstitial ad, call `CAS > Rewarded > Show` function.

![2023-01-17-20-36-22_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213014321-6c3053f5-7a80-4df4-a8f7-c7e0b7187597.png)
```cpp
UCAS::Get(this)->GetRewardedInterface()->Show();
```

## Rewarded ad status
You can check if a rewarded ad is ready by calling `CAS > Rewarded > IsReady`.

![2023-01-17-20-36-32_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213014335-3b0a90df-6fc9-4b47-a915-3de6fcad5610.png)
```cpp
UCAS::Get(this)->GetRewardedInterface()->IsReady();
```

## Manual load Rewarded ads.

> ⭐ By default, the auto-load ads mode is used and a load method does not need to be called. Call manual load ad before each show if you use LoadingManagerMode.Manual only.

![2023-01-21-00-00-33_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213796864-fa6a71fd-dda2-40fe-ba85-0feeb89ad5bc.png)
```cpp
UCAS::Get(this)->GetRewardedInterface()->Load();
```

## Rewarded ad events

The plugin has several delegates that you can bind to your events or functions. Use those to perform some actions after ads callbacks.

![2023-01-21-01-18-25_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213809151-fa77b60e-21a9-45dc-a602-924032b354df.png)
```cpp
UCAS::Get(this)->GetRewardedInterface()->OnClicked.AddDynamic(this, &AMyActor::OnAdClicked); // Bind to UFUNCTION
```

### List of Rewarded ad events

**OnShown** - Called when ad gets shown to a user.

**OnLoaded** - Called when ad gets loaded and became ready to show. Use IsReady() to make additional check.

**OnClosed** - Called when ad gets closed by a user.

**OnClicked** - Called when user clicks on ad.

**OnCompleted** - Called when ad completes to show.

**OnShowError** - Called when system fails to show an ad. 

**OnLoadError** - Called when system fails to load an ad. Returns `ErrorMessage` string with an error message of what happened wrong.