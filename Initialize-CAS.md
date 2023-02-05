Before you could show ads to a user, you must Initialize Clever Ads Solution plugin.

> ⚠️Do not use Ad interfaces before initializing the plugin. This may lead to errors or even an app crash!

![2023-01-23-15-03-18_CASDemoWidget](https://user-images.githubusercontent.com/9094898/214024378-1bf92c6f-2920-4ac6-a194-c4a58a244d04.png)
```cpp
UCAS::Get(this)->Init();
```
You can also check whenever CAS was initialized. Use `IsInitialized` if you are unsure before using ad interfaces or want to do additional checks.

![2023-01-23-15-13-18_CASDemoWidget](https://user-images.githubusercontent.com/9094898/214026478-455fe237-e957-4681-8296-33f44bcbc9f5.png)
```cpp
UCAS::Get(this)->IsInitialized();
```

You can also bind an event to CAS Initialize callback.

![2023-02-05-15-50-59_CASDemoWidget](https://user-images.githubusercontent.com/9094898/216818298-68b6f89a-904d-4b0b-97d4-bc620172f2fc.png)
```cpp
UCAS::Get(this)->OnInitialized().AddDynamic(this, &AMyActor::OnCASInitialized); // Bind to UFUNCTION
```

## Retrieve the Version Number

To programmatically retrieve the SDK version number at runtime, the plugin provides the following method:

![2023-01-23-15-05-22_CASDemoWidget](https://user-images.githubusercontent.com/9094898/214024759-7da5c2f5-5faa-48f8-8908-53c64606f776.png)
```cpp
UCAS::Get(this)->GetGeneralInerface()->GetCASVersion();
```
