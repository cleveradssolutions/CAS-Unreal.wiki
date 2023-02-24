Banner ads are rectangular image or text ads that occupy a spot on screen. They stay on screen while users are interacting with the app, and can refresh automatically after a certain period of time. If you're new to mobile advertising, they're a great place to start.

## Use Banner ads from C++

If you want to use Banner ads from C++, you might need to add next includes in your cpp file:
```cpp
#include "CASSubsystem.h"
#include "CASInterface_Banner.h"
```

## Create banner

In order to create banner call `CAS > Banner > CreateBanner` function.

![image](https://user-images.githubusercontent.com/9094898/217387851-561d3eb6-c197-4d9f-8e50-d77bb5dc43e0.png)

```cpp
UCAS::Get(this)->GetBannerInterface()->CreateBanner(ECASBannerSize::Banner);
```
## Ad Size

You can select banner size when creating a banner.

Size in dp (WxH) | Description | Availability | AdSize
-- | -- | -- | --
320x50 | Standard Banner | Phones and Tablets | Banner
728x90 | IAB Leaderboard | Tablets | Leaderboard
300x250 | IAB Medium Rectangle | Phones and Tablets | MediumRectangle
Adaptive | Adaptive banner | Phones and Tablets | Adaptive
320x50 or 728x90 | Smart Banner | Phones and Tablets | Smart

> ❕Typically, Smart Banners on phones have a BANNER size. Or on tablets a LEADERBOARD size.

### Adaptive Banners
Adaptive banners are the next generation of responsive ads, maximizing performance by optimizing ad size for each device.
To pick the best ad size, adaptive banners use fixed aspect ratios instead of fixed heights. This results in banner ads that occupy a more consistent portion of the screen across devices and provide opportunities for improved performance.

* The height of adaptive banners cannot be less than 50 dp and more than 250 dp.
* The width of adaptive banners cannot be less than 300 dp.
* The adaptive banners use fixed aspect ratios instead of fixed heights.

## Destroy banner

To destroy banner call `CAS > Banner > DestroyBanner` function.

![2023-01-17-20-36-46_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213009680-b32bc9c2-ad62-4b28-8937-9d07c75c1bfd.png)
```cpp
UCAS::Get(this)->GetBannerInterface()->DestroyBanner();
```
> ⚠️ If you need to hide and show the banner, consider using ToggleVisibilty instade of creating and destroying a banner object

### Banner visibility

You can simply hide and show the banner when you need, without reconstructing it. In order to do so, use  `CAS > Banner > ToggleVisibility`

![2023-01-17-20-37-26_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213009623-bae9ca49-716d-4067-8a24-71034a734d8b.png)
```cpp
UCAS::Get(this)->GetBannerInterface()->ToggleBannerVisibility(true);
```
You can also check if banner is visible.

![2023-01-17-20-37-08_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213009691-c2132dab-e0bf-4596-82a9-085a30d7fcad.png)
```cpp
UCAS::Get(this)->GetBannerInterface()->IsVisible();
```

### Loading banner ads

By default, banner loads and updates new ads automatically. But you can load next ad manually by using `CAS > Banner > LoadNextBanner` function.

![2023-01-17-20-37-36_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213009592-2a5c5025-9c5d-4e8e-83ce-2fc55e3ecd4a.png)
```cpp
UCAS::Get(this)->GetBannerInterface()->LoadNextBanner();
```

## Banner ad events

The plugin has several delegates that you can bind to your events or functions. Use those to perform some actions after ads callbacks.

![2023-01-21-01-41-21_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213810479-62974f2e-622d-4f5a-a612-5085e5f15ff5.png)
```cpp
UCAS::Get(this)->GetBannerInterface()->OnClicked.AddDynamic(this, &AMyActor::OnAdClicked); // Bind to UFUNCTION
```

### List of Banner ad events

**OnCreated** - Called when ad gets shown to a user. Returns `ImpressionInfo` structure with all the info about current impression.

**OnLoaded** - Called when ad gets loaded and became ready to show. Use IsReady() to make additional check.

**OnDestroyed** - Called when ad gets closed by a user.

**OnClicked** - Called when user clicks on ad.

**OnCompleted** - Called when ad completes to show.

**OnShowError** - Called when system fails to show an ad. Returns `ErrorMessage` string with an error message of what happened wrong.

## Banner refresh rate

An ad unit’s automatic refresh rate determines how often a new ad request is generated for that ad unit.
We recommended using refresh rate 30 seconds. However, you can choose any value you want longer than 10 seconds.

To set Banner refresh rate you have two options. One is set **Banner Default Refresh Interval** in `Project Settings > Clever Ads Solutions` under `Ad Settings` category.

![2023-02-05-14-45-42_Project_Settings](https://user-images.githubusercontent.com/9094898/216814537-79ef4161-65fc-4148-afd1-f2c4a42ed63c.png)

Second way to set banner refresh rate by calling 'CAS > Banner > Set Refresh Interval' function.

![2023-02-05-14-47-37_CASDemoWidget](https://user-images.githubusercontent.com/9094898/216814624-bbd0ab75-87ce-446e-92c8-77e16a24a23a.png)
```cpp
UCAS::Get(this)->GetBannerInterface()->SetRefreshInterval(35);
```