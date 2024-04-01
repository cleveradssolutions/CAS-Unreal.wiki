
| Prerequisites             |       |
| ------------------------- | ----- |
| Target iOS                | 13.0+ |
| Xcode                     | 15.1+ |
## Install CocoaPods
iOS dependencies are identified using  [CocoaPods](https://guides.cocoapods.org/using/getting-started.html).  
Make sure that CocoaPods is installed called terminal command:
```sh
pod --version
```
Install if not found command to Homebrew:
```sh
brew install cocoapods
```
Or RubyGems:
```sh
sudo gem install cocoapods
```

The CAS plugin will **automatically integrate third-party frameworks** and resource bundles from the CocoaPods repository for the selected ad networks in the CAS Config window before packaging the application.

## Disable Bitcode
Building with bitcode is no longer supported. [Apple deprecated Bitcode](https://developer.apple.com/documentation/Xcode-Release-Notes/xcode-14-release-notes) in Xcode 14.  
You should disable Bitcode by navigating to `Edit > Project Settings > Platforms > iOS` section.

> [!NOTE]  
> Starting from version 5.2, Unreal Engine no longer utilizes Bitcode in iOS builds.  

## Modern XCode build issue
The Modern XCode build does not copy additional resources correctly.  

You can check whether the Modern Xcode build is active for of your project in 5.3+ by navigating to `Edit > Project Settings > Platforms > Xcode Projects` and examining the property:
 - [ ] Modernized Xcode

> [!NOTE]  
> If you are not using the Modern Xcode build, feel free to skip this step; the file will be successfully copied automatically.

Please follow the steps below for the correct copying of resources into the application:
1. Open XCode project for iOS platform
2. Select App Target settings
3. Open Build Phases tab
4. Expand Copy Bundle Resources section
5. Press `+` button
6. Insert the path to the `cas_settings.json` file if it exists in the folder. 
```
UnrealProjectRoot/Plugins/CAS-Unreal/Source/ThirdParty/IOS/cas_settings.json
```
<img width="650" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/23efd1a1-8cdd-49cf-a7c2-0e47fab2721d">

> [!NOTE]  
> The resource file name may have any prefix depending on the application identifier; you should not rename the file.
## SKAdNetwork
SKAdNetwork is a privacy safe method provided by Apple for ad networks to track installs. Up until iOS 14, most ad network campaign attribution has been based on a user's IDFA, but on iOS 14 and beyond, IDFAs will be less usable as a way to attribute which users have installed based on which ads they have interacted with.

The CAS Unreal Plugin **automatically updates** your app’s `Info.plist` with network-specific identifiers.

## Exclude Frameworks
Sometimes when multiple different plugins are used in a project, they may utilize the same frameworks. Each plugin will package its own version of frameworks, which can lead to issues during code linking. You will need to decide which frameworks should remain in the package and which ones need to be excluded.  
To exclude frameworks required for the CAS Plugin, utilize the `Config/DefaultEngine.ini` file in your project. Add the following lines to the file with the names of the frameworks that need to be excluded from the package.
```ini
[CASPluginBuildConfig]
+ExcludeFrameworks="Framework1NameWitoutExtension"
+ExcludeFrameworks="Framework2NameWitoutExtension"
```

> [!NOTE]  
> Be cautious, although you can exclude frameworks from the package, the package will not build if the referenced code is not found.

## Unreal Engine 4 compatibility for XCode (Apple clang) 15
The Clang 15 update introduced some compilation flags. You need to disable these new flags to ensure that Unreal Engine 4 code remains compatible and compiles without errors.

Open the files of your project `Source/ProjectName.Target.cs` and `Source/ProjectNameEditor.Target.cs` and add the following lines to the constructor of the class.
```csharp
if (Target.Platform == UnrealTargetPlatform.Mac || Target.Platform == UnrealTargetPlatform.IOS)
{
	bOverrideBuildEnvironment = true;
	// Xcode 15
	AdditionalCompilerArguments += " -Wno-deprecated-builtins";
	AdditionalCompilerArguments += " -Wno-error=single-bit-bitfield-constant-conversion";

	// Xcode 14
	AdditionalCompilerArguments += " -Wno-error=bitwise-instead-of-logical";
	AdditionalCompilerArguments += " -Wno-error=deprecated-declarations";
	AdditionalCompilerArguments += " -Wno-error=unqualified-std-cast-call";
	AdditionalCompilerArguments += " -Wno-error=unused-but-set-variable";
}
```

***
> 🔗 **Done! What’s Next?**  
>
> - Read about compliance with the [Apple Kids Category](https://github.com/cleveradssolutions/CAS-iOS/wiki/Apple-Kids-Category).
> - Make sure you are [Include Android](Include-Android) platform as well.