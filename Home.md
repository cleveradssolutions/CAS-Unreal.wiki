
| Prerequisites |         |
| ------------- | ------- |
| Unreal Engine | 4.27.2+ |
## Add the Plugin to Your Project
1. Open Project root directory.
2. Create `Plugins` folder at the same level as the standard `Source` folder.
3. Download latest [Source code(zip)](https://github.com/cleveradssolutions/CAS-Unreal/releases/latest) and unpack archive to the `Plugins` directory.  
  You can also simply clone the git plugin repository into the Plugins directory.

You can also find precompiled (with binaries) CAS.AI plugin packages in the list of assets attached to the GitHub release. Please note that these packages are built only for specific versions of Unreal Engine and cannot be used with other versions.

> [!NOTE]  
> To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Unreal?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Unreal/subscription)   

Check your project structure after adding the `uplugin`:
```md
UnrealProjectRoot
├── Content
├── Plugins
│   ├── CAS-Unreal
│   │   ├── CleverAdsSolutions.uplugin
├── Source
```

## Import the Plugin into Unreal
To use the CAS Unreal Plugin from C++ scripts, you need add `CleverAdsSolutions` module as a dependency to the `PublicDependencyModuleNames` array inside of your app’s `<PROJECTNAME>.Build.cs` file:
```csharp
PublicDependencyModuleNames.Add("CleverAdsSolutions");
```

<img width="671" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/0f7e845b-2bba-41dc-9e96-d8402a7fef72">

## Project structure for Windows machine
When building an application on a Windows machine, it is crucial to ensure that your project folder is located on the same drive as the Unreal Engine installation directory. (e.g., both on `C:` or both on `D:`)  
Unreal Engine relies on specific paths and directories during the build process. If the project and Unreal Engine are located on different drives, it may cause path resolution problems, leading to potential build failures or incorrect behavior.

***
> 🔗 **Done! What’s Next?**  
> 
> - [Configuring plugin](Configuring-SDK)
