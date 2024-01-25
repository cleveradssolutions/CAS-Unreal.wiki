> :zap: Before you start  
> Make sure you have correctly [Initialize CAS](Initialize-CAS). 
 
CAS.AI enables you to access detailed information for each impression through the impressions callback APIs. The information includes, for example, which demand source served the ad, the expected or exact revenue associated with it. In addition, it contains granular details to allow you to analyze and, ultimately, optimize user acquisition strategies. 

## Ad Impression
`FCASImpressionInfo` is an struct for getting detailed information about the current ad impression, such as revenue and ad creative details.  

```cpp

UCASMobileAds::OnAdsImpression.AddLambda([=](const FCASImpressionInfo& info){
    // Get ad details using info parameter
});
```
<img width="576" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/3500af59-316b-4e78-a8c1-8b5006fcd43c">
### Ad revenue
The revenue generated for the 1000 impressions in USD. 
```cpp
float cpm = info.RevenueCPM;
```

### Ad creative
You can also retrieve information about the current ad (such as its mediated network and creative ID), and you will be able to report creative issues for that ad to our Ad review team.
```cpp
FString PlacementType = info.PlacementType;
FString CreativeId = info.CreativeID;
FString NetworkName = info.Network;
FString NetworkUnitId = info.UnitID;
```

> [!WARNING]  
> `impression.creativeIdentifier` may return empty string.

### User ad summary 
CAS count the number of ad impressions and the total revenue of all formats at the time of a new impression. 
```cpp
int totalImpressions = info.TotalImpressions;
float totalRevenue = info.LifetimeRevenue;
```

> [!NOTE]  
> Progress is saved between sessions until the user clears your app's data.

## Automatic collect ad revenue
The CleverAdsSolution SDK have feature to automatically logs the [ad_impression](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Event#public-static-final-string-ad_impression) event whenever your users see an ad impression. Optionally, the alternative event name can be `CAS_Impression`.  

⭐ Contact support for details of enabling automatic logs the events to Google Analytics from your CAS application.