> [!WARNING]
> Wiki documentation is being updated.

The Return Ads which is displayed once the user returns to your application after a certain period of time.
To minimize the intrusiveness, short time periods are ignored.
Return ads are disabled by default.

## Enable Return ads
If you want to enable the Return Ads, simply check the corresponding option in `Project Settings > Clever Ads Solutions` under `Ad Types` category.

![2023-02-05-14-54-48_Project_Settings](https://user-images.githubusercontent.com/9094898/216814909-bb49e4c3-9975-4231-b180-4ac3255f6554.png)

## Events

Return ads have delegates to bind to perform actions after return ads.

![2023-02-05-14-58-33_CASDemoWidget](https://user-images.githubusercontent.com/9094898/216815050-bcb47130-7b76-4f69-ae92-09150d66d59d.png)

### List of Return ad events

**OnShown** - Called when ad gets shown to a user. Returns `Impression` structure with info about showing ad.

**OnClosed** - Called when ad gets closed by a user.

**OnClicked** - Called when user clicks on ad.

**OnCompleted** - Called when ad completes to show.

**OnShowError** - Called when system fails to show an ad. Returns `ErrorMessage` string with an error message of what happened wrong.

## Disable the ad
When you no longer want to show ads to users after they return to the app, call the following method.

![2023-02-05-15-02-25_CASDemoWidget](https://user-images.githubusercontent.com/9094898/216815359-a9c7bfaa-b546-4de3-9663-d3e533399ebe.png)
```cpp
UCAS::Get(this)->GetReturnAdsInterface()->DisableAppReturnAds();
```

## Skip next return
You can call this method when you intentionally redirect the user to another application (for example Google Play) and do not want them to see ads when they return to your application.

![2023-02-05-15-02-29_CASDemoWidget](https://user-images.githubusercontent.com/9094898/216815365-492be6ba-0ded-41f9-9f17-fa756585bf97.png)
```cpp
UCAS::Get(this)->GetReturnAdsInterface()->SkipNextAppReturnAds();
```