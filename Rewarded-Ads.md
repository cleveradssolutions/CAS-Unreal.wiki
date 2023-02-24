Rewarded ads are full-screen ads that cover the interface of their host app. They're typically displayed at natural transition points in the flow of an app, such as during the pause between levels in a game. When an app shows an interstitial ad, the user has the choice to either tap on the ad and continue to its destination or close it and return to the app.

## Use Rewarded ads from C++

If you want to use Rewarded ads from C++, you might need to add next includes in your cpp file:
```cpp
#include "CASSubsystem.h"
#include "CASInterface_Rewarded.h"
```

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

**OnShown** - Called when ad gets shown to a user. Returns `ImpressionInfo` structure with all the info about current impression.

**OnLoaded** - Called when ad gets loaded and became ready to show. Use IsReady() to make additional check.

**OnClosed** - Called when ad gets closed by a user.

**OnClicked** - Called when user clicks on ad.

**OnCompleted** - Called when ad completes to show.

**OnShowError** - Called when system fails to show an ad. Returns `ErrorMessage` string with an error message of what happened wrong.

**OnLoadError** - Called when system fails to load an ad. Returns `ErrorMessage` string with an error message of what happened wrong.

## Allow Interstitial ads
Sometimes a situation occurs when filling Rewarded ads is not enough, in this case, you can allow the display of Interstitial ads to receiving a reward in any case. This option will compare ad cost and serve regular interstitial ads when rewarded video ads are expected to generate less revenue.
Interstitial Ads does not require watching the video to the end, but the `OnComplete` event will be invoked in any case.

Disabled by default. To enable, check **Allow Interstitial When Rewards Cost Are Lower** in `Project Settings > Clever Ads Solutions` under `Ad Settings` category.

![2023-02-05-15-37-47_Project_Settings](https://user-images.githubusercontent.com/9094898/216816512-20a89c60-c206-4542-bdcd-3125e787700a.png)

