Interstitial ads are full-screen ads that cover the interface of their host app. They're typically displayed at natural transition points in the flow of an app, such as during the pause between levels in a game. When an app shows an interstitial ad, the user has the choice to either tap on the ad and continue to its destination or close it and return to the app.

## Use Interstitial ads from C++

If you want to use Interstitial ads from C++, you might need to add next includes in your cpp file:
```cpp
#include "CASSubsystem.h"
#include "CASInterface_Interstitial.h"
```

## Show Interstitial ad

In order to show interstitial ad, call `CAS > Interstitial > Show` function.

![2023-01-17-20-35-38_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213013928-c3f018a9-9972-435a-95f3-6673ba7b53fd.png)
```cpp
UCAS::Get(this)->GetInterstitialInterface()->Show();
```

## Interstitial ad status
You can check if interstitial ad is ready by calling `CAS > Interstitial > IsReady`.

![2023-01-17-20-35-49_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213014169-f406c4b5-8a2e-49d6-b0c3-6dbda5ef18bd.png)
```cpp
UCAS::Get(this)->GetInterstitialInterface()->IsReady();
```

## Manual load Interstitial ads

> ⭐ By default, the auto-load ads mode is used and a load method does not need to be called. Call manual load ad before each show if you use LoadingManagerMode.Manual only.

![2023-01-21-00-08-04_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213796440-9741fe57-fb54-47fe-bbe7-7b782a29da87.png)
```cpp
UCAS::Get(this)->GetInterstitialInterface()->Load();
```

## Interstitial ad events

The plugin has several delegates that you can bind to your events or functions. Use those to perform some actions after ads callbacks.

![2023-01-17-21-15-29_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213807651-85dbd48f-21b9-4e50-a38b-31d1753d2513.png)
```cpp
UCAS::Get(this)->GetInterstitialInterface()->OnClicked.AddDynamic(this, &AMyActor::OnAdClicked); // Bind to UFUNCTION
```

### List of Interstitial ad events

**OnShown** - Called when ad gets shown to a user. Returns `ImpressionInfo` structure with all the info about current impression.

**OnLoaded** - Called when ad gets loaded and became ready to show. Use IsReady() to make additional check.

**OnClosed** - Called when ad gets closed by a user.

**OnClicked** - Called when user clicks on ad.

**OnCompleted** - Called when ad completes to show.

**OnShowError** - Called when system fails to show an ad. Returns `ErrorMessage` string with an error message of what happened wrong.

**OnLoadError** - Called when system fails to load an ad. Returns `ErrorMessage` string with an error message of what happened wrong.

## Minimum interval between impressions
You can limit the posting of an interstitial ad to a period of time in seconds after the ad is closed, during which display attempts will fail. Unlimited by default 0 seconds.

That the interval starts only after the Interstitial Ad closes AdCallback.onClosed(). During the interval after ad closed, display attempts will fire event AdCallback.onShowFailed().

You can specify minimal interval before initialization in `Projects Settings > Clever Ads Solutions` under `Ad Settings` category.

![2023-02-05-15-14-01_Project_Settings](https://user-images.githubusercontent.com/9094898/216815631-2bba7a3a-7fcd-48e5-9f47-823e078aa774.png)

To set interval manually, you can call `CAS > Interstitial > SetMinimumInterval` function:

![2023-02-05-15-11-50_CASDemoWidget](https://user-images.githubusercontent.com/9094898/216815506-96c3d7d8-880b-4b46-909b-9a058df77ca4.png)
```cpp
UCAS::Get(this)->GetInterstitialInterface()->SetMinimumInterval(30);
```


If you need to wait for a period of time after the start of the app or after showing a Rewarded Ad until the next Interstitial Ad impression, then call the following method:

![2023-02-05-15-11-55_CASDemoWidget](https://user-images.githubusercontent.com/9094898/216815504-db4c0c7b-bb2b-4359-b458-241bc5bf02cf.png)
```cpp
UCAS::Get(this)->GetInterstitialInterface()->RestartInterval();
```

> ⭐ We recommend to define the interstitial ad impression interval once before mediation manager is initialized to be able to override the value remotely via the web interface.