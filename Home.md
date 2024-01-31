:zap: Prerequisites:
- Unreal Engine 4.27.2+
- Minimum Android API 21 or higher
- Xcode 14.3 or higher
- Target iOS 13.0 or higher
***
## Add the Plugin to Your Project
1. Open Project root directory.
2. Create `Plugins` folder at the same level as the standard `Source` folder.
3. Download latest [Source code(zip)](https://github.com/cleveradssolutions/CAS-Unity/releases/latest) and unpack archive to the `Plugins` directory.

Check your project structure after adding the `uplugin`:
```md
UnrealProjectRoot
├── Content
├── Plugins
│   ├── CAS-Unreal
│   │   ├── CleverAdsSolutions.uplugin
├── Source
```

> [!NOTE]  
> You can also simply clone the git plugin repository into the Plugins directory.
## Import the Plugin into Unreal
To use the CAS Unreal Plugin from C++ scripts, you need add `CleverAdsSolutions` module as a dependency to the `PublicDependencyModuleNames` array inside of your app’s `<PROJECTNAME>.Build.cs` file:
```csharp
PublicDependencyModuleNames.Add("CleverAdsSolutions");
```

<img width="671" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/0f7e845b-2bba-41dc-9e96-d8402a7fef72">

***
> 🔗 **Done! What’s Next?**  
> 
> - [Configuring native SDK](Configuring-SDK)
