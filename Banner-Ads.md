Banner ads are rectangular image or text ads that occupy a spot on screen. They stay on screen while users are interacting with the app, and can refresh automatically after a certain period of time. If you're new to mobile advertising, they're a great place to start.

## Create banner

In order to create banner call `CAS > Banner > CreateBanner` function.

![2023-01-17-20-36-39_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213009658-798d155d-5424-4a08-a6a6-076ac15fead7.png)
```cpp
UCAS::Get(this)->GetBannerInterface()->CreateBanner();
```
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

**OnCreated** - Called when ad gets shown to a user.

**OnLoaded** - Called when ad gets loaded and became ready to show. Use IsReady() to make additional check.

**OnDestroyed** - Called when ad gets closed by a user.

**OnClicked** - Called when user clicks on ad.

**OnCompleted** - Called when ad completes to show.

**OnShowError** - Called when system fails to show an ad. 