After you [install the plugin](https://github.com/cleveradssolutions/CAS-Unreal/wiki/Project-setup), you must configure SDK. Everything can be done through Unreal Editor.

Open `Project Settings` and navigate `Clever Ads Solutions` in `Plugins` category.

You will see several configuration options there that you must set up properly.

![image](https://user-images.githubusercontent.com/9094898/212948661-d520911e-ad38-42e3-8e1d-2aefffc2f213.png)

## Manager Ids

**AndroidCASAppID** - CAS App ID for Android. In most cases, a CAS ID is the same as your application package name. 

You can find a project package name under `Project Settings > Android`

![image](https://user-images.githubusercontent.com/9094898/212950948-9ba5e359-21e7-4a4d-a581-fa3e9728bc0d.png)

**IOSCASAppID** - CAS App ID for IOS. In most cases, a CAS ID is the same as your application store ID.

You can find an app's store ID in the URL of your app’s Apple App Store listing. For example, the URL of an app page is `apps.apple.com/us/app/id123456789`. The app's store ID is `123456789`.

### Google AdMob Ids

You must also set up Google AdMob IDs, which you can find in AdMob console.

**AndroidAdMobAppID** - AdMob App ID for Android

**IOSAdmobAppID** - AdMob App ID for IOS

> ‼️ Right now Google AdMob is enabled by default in the plugin. If you do not setup AdMob Ids your app will crash at launch
