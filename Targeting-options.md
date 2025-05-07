You can now easily tailor the way you serve your ads to fit a specific audience!  
You’ll need to inform our servers of the users’ details so the SDK will know to serve ads according
to the segment the user belongs to.

## User Id
The userID is a unique identifier supplied by your application and must be static for each user across sessions. 
```cpp
UCASMobileAds::SetUserIDForAds(SomeStringWithID);
```

> [!WARNING]  
> Your userID should not contain any personally identifiable information such as  an email address, screen name, Android ID (AID), Apple Advertising ID (IDFA), or Google Advertising ID (GAID).

## User Age

Set user age. Limitation: 1-99 and 0 is 'unknown'.

```cpp
UCASMobileAds::SetUserAgeForAds(12);
```
<img width="143" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/26228775-a985-4cf7-90fd-2893dca90256">

## User Gender

Set user gender.

```cpp
UCASMobileAds::SetUserGenderForAds(ECASGender::Male);
```
<img width="218" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/f51d78e4-1c22-42f3-b2f8-3d09e2fcef61">

***
>  🔗 **Done! What’s Next?**  
> 
> - [Initialize Ads](Initialize-CAS) before using ad formats.