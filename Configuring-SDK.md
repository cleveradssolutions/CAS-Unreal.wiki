After you [install the plugin](https://github.com/cleveradssolutions/CAS-Unreal/wiki/Project-setup), you must configure SDK. Everything can be done through Unreal Editor.

Open `Project Settings` and navigate `Clever Ads Solutions` in `Plugins` category.

You will see several configuration options there that you must set up properly.

![2023-02-05-14-42-11_Project_Settings](https://user-images.githubusercontent.com/9094898/216814393-dd92109d-9185-454e-b76b-87aa30c0d3b6.png)

## Manager Ids
### AndroidCASAppID
CAS App ID for Android. In most cases, a CAS ID is the same as your application package name. 

You can find a project package name under `Project Settings > Android`

![image](https://user-images.githubusercontent.com/9094898/212950948-9ba5e359-21e7-4a4d-a581-fa3e9728bc0d.png)

### IOSCASAppID
CAS App ID for IOS. In most cases, a CAS ID is the same as your application store ID.

You can find an app's store ID in the URL of your app’s Apple App Store listing. For example, the URL of an app page is `apps.apple.com/us/app/id123456789`. The app's store ID is `123456789`.

## Ads processing
CAS have functionality to limit the processing of specific AdType.
This can be useful when you need to improve application performance by turning off unused formats.
Or if you have determined that the user will no longer need to be shown ads, for example after purchase.

List the AdTypes that will be used in your application can be found in 'Project Settings > Clever Ads Solutions' under 'AdTypes' category:

![2023-02-05-14-40-21_Project_Settings](https://user-images.githubusercontent.com/9094898/216814321-76f7dbaf-9a26-4fc4-ab99-d61ec112bcc6.png)

🌟 Your choice helps us to configure mediation in the most effective way for you, depending on the chosen ad formats.

## Ads Solution
Clever Ads Solutions provide ready-made solutions for you to choose from. Such solutions do not require you to select each network adapter separately in dependencies.

You can select solution in `Project Settings > Clever Ads Solutions` under `Network` category.

![2023-01-21-01-07-09_CASPluginProject_-_Unreal_Editor](https://user-images.githubusercontent.com/9094898/213805637-efa88b63-461c-4144-82fa-cc0053cdfb0b.png)

An **Optimal** Ads Solutions contains a number of stable partner networks that are recommended for use in most applications.

A **Families** Ads Solutions designed for applications tagged at a children's audience.
The solution is fully compatible with apps in the [Google Families Ads Program](https://github.com/cleveradssolutions/CAS-Android/wiki/Google-Plays-Families-Policy), read more below.

Select `Custom` to select adapters manually, which you want to include in your project

> ⭐ You can select different solutions or networks for Android or IOS

In the following table, you can see all the ad networks supported by Clever Ads Solutions. And a list of partners that are included in the Optimal and Families Ads solutions.

> ⚠️ Please note, that some of those networks might not be available in Unreal Engine plugin of Clever Ads Solutions. Those networks will be added in future

<!--StartFragment-->

Network | Banner | Interstitial | Rewarded | Optimal | Families | Notes
-- | -- | -- | -- | -- | -- | --
[CAS Base](https://cleveradssolutions.com/) | ☑️ | ☑️ | ☑️ | ☑️ | ☑️ | [Notes](https://github.com/cleveradssolutions/CAS-Android/releases)
[Google Ads](https://admob.google.com/home) | ☑️ | ☑️ | ☑️ | ☑️ | ☑️ | [Notes](https://developers.google.com/admob/android/rel-notes)
[Unity Ads](https://unity.com/solutions/unity-ads) | ☑️ | ☑️ | ☑️ | ☑️ | ☑️ | [Notes](https://github.com/Unity-Technologies/unity-ads-android/releases)
[IronSource](https://www.ironsrc.com/) | ➖ | ☑️ | ☑️ | ☑️ | ☑️ | [Notes](https://developers.ironsrc.com/ironsource-mobile/android/sdk-change-log)
[AdColony](https://www.adcolony.com/) | ☑️ | ☑️ | ☑️ | ☑️ | ☑️ | [Notes](https://github.com/AdColony/AdColony-Android-SDK/blob/master/CHANGELOG.md)
[Kidoz](https://kidoz.net/) | ☑️ | ☑️ | ☑️ | ➖ | ☑️ | [Notes](https://github.com/Kidoz-SDK/KIDOZ_Android_SDK_Example-Android-Studio/blob/master/CHANGELOG.md)
[SuperAwesome](https://www.superawesome.com/) | ☑️ | ☑️ | ☑️ | ➖ | ☑️ | [Notes](https://github.com/SuperAwesomeLTD/sa-mobile-sdk-android/blob/master/CHANGELOG.md)
[Vungle](https://vungle.com/) | ☑️ | ☑️ | ☑️ | ☑️ | ☑️ | [Notes](https://github.com/Vungle/Android-SDK/blob/master/CHANGELOG.md)
[AppLovin](https://www.applovin.com/) | ☑️ | ☑️ | ☑️ | ☑️ | ☑️ | [Notes](https://github.com/AppLovin/AppLovin-MAX-SDK-Android/releases)
[InMobi](https://www.inmobi.com/) | ☑️ | ☑️ | ☑️ | ☑️ | ☑️ | [Notes](https://github.com/InMobi/sdk-sample-code-android/blob/master/sdk/ChangeLog.md)
[Meta AN](https://www.facebook.com/business/marketing/audience-network) | ☑️ | ☑️ | ☑️ | ☑️ | ➖ | [Notes](https://developers.facebook.com/docs/audience-network/changelog-android)
[MyTarget](https://target.my.com/) | ☑️ | ☑️ | ☑️ | ☑️ | iOS Only | [Notes](https://target.my.com/help/partners/androidhistory/en)
[Mintegral](https://www.mintegral.com/) | ☑️ | ☑️ | ☑️ | ☑️ | iOS Only | [Notes](http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-android&lang=en)
[Pangle](https://www.pangleglobal.com/) | ☑️ | ☑️ | ☑️ | ☑️ | iOS Only | ➖
[Tapjoy](https://www.tapjoy.com/) | ➖ | ☑️ | ☑️ | ☑️ | iOS Only | [Notes](https://dev.tapjoy.com/en/android-sdk/Changelog/)
[Yandex Ads](https://yandex.com/dev/mobile-ads) | ☑️ | ☑️ | ☑️ | ☑️ | ➖ | [Notes](https://github.com/yandexmobile/yandex-ads-sdk-android/blob/master/SDK/mobileads/CHANGELOG.md)
[Chartboost](https://www.chartboost.com/) | ☑️ | ☑️ | ☑️ | ➖ | ➖ | [Notes](https://answers.chartboost.com/en-us/child_article/android-amazon)
[DigitalTurbine](https://www.digitalturbine.com/) | ☑️ | ☑️ | ☑️ | ➖ | ➖ | [Notes](https://developer.digitalturbine.com/hc/en-us/articles/360010834177-Marketplace-Android-Changelog)

<!--EndFragment-->
