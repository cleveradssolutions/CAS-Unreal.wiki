Interstitial ads are full-screen ads that cover the interface of their host app. They're typically displayed at natural transition points in the flow of an app, such as during the pause between levels in a game. When an app shows an interstitial ad, the user has the choice to either tap on the ad and continue to its destination or close it and return to the app.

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

## Manual load Interstitial ads.

> ⭐ By default, the auto-load ads mode is used and a load method does not need to be called. Call manual load ad before each show if you use LoadingManagerMode.Manual only.

![2023-01-21-00-08-04_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213796440-9741fe57-fb54-47fe-bbe7-7b782a29da87.png)
```cpp
UCAS::Get(this)->GetInterstitialInterface()->Load();
```
