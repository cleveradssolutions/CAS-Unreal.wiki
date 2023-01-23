Before you could show ads to a user, you must Initialize Clever Ads Solution plugin.

> ⚠️Do not use Ad interfaces before initializing the plugin. This may lead to errors or even an app crash!

![2023-01-23-15-03-18_CASDemoWidget](https://user-images.githubusercontent.com/9094898/214024378-1bf92c6f-2920-4ac6-a194-c4a58a244d04.png)
```cpp
UCAS::Get(this)->Init();
```

## Retrieve the Version Number

To programmatically retrieve the SDK version number at runtime, the plugin provides the following method:

![2023-01-23-15-05-22_CASDemoWidget](https://user-images.githubusercontent.com/9094898/214024759-7da5c2f5-5faa-48f8-8908-53c64606f776.png)
```cpp
UCAS::Get(this)->GetGeneralInerface()->GetCASVersion();
```
