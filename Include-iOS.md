> :zap: Before you start  
> Make sure you have correctly [Configuring SDK](Configuring-SDK).

- [Install Cocoapods](#install-cocoapods)
- [SKAdNetwork](#skadnetwork)
***
## Install Cocoapods
iOS dependencies are identified using  [Cocoapods](https://cocoapods.org). CocoaPods resolve is run as a post build process step.  
Make sure that Cocoapods is installed: 
In the Unity editor, select: `Assets > External Dependency Manager > iOS Resolver > Install Cocoapods`  

## SKAdNetwork
SKAdNetwork is a privacy safe method provided by Apple for ad networks to track installs. Up until iOS 14, most ad network campaign attribution has been based on a user's IDFA, but on iOS 14 and beyond, IDFAs will be less usable as a way to attribute which users have installed based on which ads they have interacted with.

The CAS Unreal Plugin **automatically updates** your app’s `Info.plist` with network-specific identifiers.

***
> 🔗 **Done! What’s Next?**  
>
> - Read about compliance with the [Apple Kids Category](https://github.com/cleveradssolutions/CAS-iOS/wiki/Apple-Kids-Category).
> - Make sure you are [Include Android](Include-Android) platform as well.