### Prerequisites:

* Unreal Engine version
  * 4.26, 4.27
* Android
  * https://docs.unrealengine.com/4.26/en-US/SharingAndReleasing/Mobile/Android/Setup/AndroidStudio/
  * Target SDK (API) - 31
  * Minimum SDK (API) - 24
  * SDK API Level - android-31
* IOS
  * https://docs.unrealengine.com/5.0/en-US/setting-up-an-unreal-engine-project-for-ios/
  * XCode 14 to package project for IOS. XCode 13+ to build plugin for use in Editor.
  * You will need UE source version in order to [compile with XCode 14 for IOS](https://github.com/cleveradssolutions/CAS-Unreal/wiki/Building-Unreal-Engine-4-with-XCode-14).
  * Provision profiles or automatic signing enabled

## Download and install the plugin

### Option 1
Clone the repository inside `Project/Plugins/` using any git tool you want.

You can also clone the repository to any other folder and then move it to `Project/Plugins/`.

### Option 2
Download a zip archive from git repo or releases page. Create a folder inside `Project/Plugins/` and place the plugin inside.

Your plugin path should look like this `Project/Plugins/CleverAdsSolutions/CleverAdsSolutions.uplugin`

## Compile the plugin
If you downloaded/cloned a version without binary files, you should also perform next steps:
1. Regenerate project files
2. Open up code project using Visual Studio, Rider or other IDE.
3. Compile the project. After compilation, you should be able to open up the project and use the plugin.

> ⚠️ If you plan to use a plugin from C++, you need to add the next line to your `Project.build.cs`.
> ```cs
> PrivateDependencyModuleNames.Add("CleverAdsSolutions");
> ```

> ⚠️ For building project for IOS platform you will need UE4 Github version in order to package game successfully using XCode 14. Make sure to follow [UE4 & XCode 14](https://github.com/cleveradssolutions/CAS-Unreal/wiki/Building-Unreal-Engine-4-with-XCode-14) guide


## Enable plugin

Open up an editor and make sure `CleverAdsSolutions` plugin is enabled in `Plugins` window.

![2023-01-21-00-21-45_CASPluginProject_-_Unreal_Editor](https://user-images.githubusercontent.com/9094898/213798607-d4df88e9-f782-45cf-abf9-523be38f142c.png)

## Configure the plugin

[Configure SDK](https://github.com/cleveradssolutions/CAS-Unreal/wiki/Configuring-SDK)

[Link the project](https://github.com/cleveradssolutions/CAS-Unreal/wiki/Link-the-project)