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
