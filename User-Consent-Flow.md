> :zap: Before you start  
> Make sure you have correctly [Privacy Regulations](Privacy-Regulations). 

In order for CAS and our ad providers to deliver ads that are more relevant to your users, as a mobile app publisher, you need to collect explicit user consent.

> [!NOTE]  
> If you implement a CMP that is compliant with IAB TCF v2 ([Transparency & Consent Framework](https://iabeurope.eu/tcf-2-0/)) for your user consent flow, the CAS SDK supports sending the TCF v2 consent to networks. In this case, the CAS Consent Flow will not be shown to the user.

> [!WARNING]  
> If you integrate your own CMP flow, make sure the flow completes before you initialize the CAS SDK.
### 1. Asking Apple's user permission to track them or access their device’s advertising identifier
With iOS 14.5 and later, you need to receive the user’s permission through the AppTrackingTransparency framework in order to track them or access their device’s advertising identifier. 

> [!WARNING]  
>  If an iOS App does not present this request, the IDFA will automatically be zeroed out, which may lead to a significant loss in ad revenue.

> [!NOTE]  
> Read more about Asking Permission to Track and AppTrackingTransparency Framework on [Apple developer page](https://developer.apple.com/app-store/user-privacy-and-data-use/)

### 2. Opt-in consent for the collection and use of personal data in the regions covered by GDPR, CCPA, LGPD, PIPEDA.
Any businesses established are required to comply with GDPR in Europe, CCPA in California, LGPD in Brazil, PIPEDA in Canada or risk facing heavy fines.

> [!NOTE]  
> Keep in mind that it’s best to contact qualified legal professionals, if you haven’t done so already, to get more information and be well-prepared for compliance.  
> 
> Read more about:
> - GDPR - [General Data Protection Regulation](https://gdpr-info.eu)
> - CCPA - [The California Consumer Privacy Act](https://theccpa.org)
> - LGPD - [General Personal Data Protection Act](https://lgpd-brazil.info)
> - PIPEDA - [The _Personal Information Protection and Electronic Documents Act](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/)

To provide users of your app with a consent dialog, review the possible solutions and select one for your app.
 - Standalone CAS [Automatic Consent Flow](#automatic-consent-flow). This means you don't need to add anything else.
 - [Custom Consent Logic](#custom-consent-logic) if you are using your own or a third-party party consent mechanism. 
## Automatic consent flow
The automatic ask for consent from the user introduced in CAS 3.0. To get consent for collecting personal data of your users, we suggest you use a built-in Consent Flow, comes with a pre-made consent form that you can easily present to your users. That means you no longer need to create your own consent window.  

The user will see the consent flow when your app initialize ads. When the user completes the flow, the SDK fire `OnConsentFlowDismissed` event.
```cpp
UCASMobileAds::OnConsentFlowDismissed.AddLambda([=](){
    UE_LOG(LogTemp, Log, TEXT("User Consent Flow dismissed"));
});
```

The initialization completion event will also be called only after the consent dialog is dismissed, so you can simple use one event.
```cpp
UCASMobileAds::OnAdsInitialized.AddLambda([=](const FCASInitialConfig& Config){
    UE_LOG(LogTemp, Log, TEXT("User Consent Flow dismissed and Ads Initialized"));
});
```
<img width="271" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/f21f80c2-7300-4211-8b4f-fea429bf8171">

> [!IMPORTANT]  
>  You must wait until the user finishes the consent flow before you initialize third-party SDKs (such as MMPs or analytics SDKs). For this reason, initialize such SDKs from within your initialization-completion callback. If you were to initialize these third-party SDKs before the user completes the consent flow, these third-party SDKs would not be able to access relevant identifiers and you would suffer a material impact on measurement, reporting, and ad revenue.

### Overview flow
### Android Consent Flow

<img src="https://user-images.githubusercontent.com/22005013/218118535-3df0c988-93ab-435a-83e0-5f737f627a0b.jpg"  width="300" height="330">

#### iOS Consent Flow
![iOSConsentFlow](https://user-images.githubusercontent.com/22005013/218103785-ae6d0ad8-cc7a-41d6-9132-3dd2bfbdb8b1.jpg)

1. Pre-request user permission form for tracking.
2. System request from Apple App Tracking Transparency framework.
3. Opt-in consent for the collection and use of personal data in the regions covered by GDPR, CCPA, LGPD, PIPEDA.

> [!NOTE]  
>  Above are screenshots of the built-in CAS Consent Flow; Google User Messaging Platform dialog looks different. 
#### Users will not see the ATT request if at least one of the following is true
- Users using iOS versions below 14.5
- Users who have indicated that they do not allow apps to ask to track them, by setting *Settings > Privacy, Allow Apps to Request to Track*
- Users with child accounts, or who are under age 18, who are signed in via their Apple ID
- Users who have already answered so far
- The app does not have a usage tracking description in **Info.plist** under `NSUserTrackingUsageDescription` key

#### Users will not see the Consent dialog if at least one of following is true
- Users located in regions that are not covered by information protection
- Users who are subject to COPPA restrictions.
- Users who have seen the Google User Messaging Platform form.
- Users for whom consent is defined in the `UCASMobileAds::SetUserConsentForAds`

### Disable auto ask consent flow
CAS consent flow is enabled by default. You can disable the consent flow in `Edit > Project Settings > Plugins > CAS.AI Config - [Platform]` menu.
## Manual consent flow
To display the consent dialog at any time separately from the initialization of advertising using the following method.
```cpp
UCASMobileAds::ShowAdConsentFlow();
```
<img width="218" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/db63b7b1-cbfd-489a-b3d9-1cbf71553bcc">

If you need to perform any actions after the user has made a choice the dialog, subscribe to   `OnConsentFlowDismissed` event.  

## Meta Audience Network Data Processing Options for Users in California
The CAS does not support your handling of CCPA opt-out values for Meta Audience Network, you must work directly with the network to  purposes of your obligations for CCPA compliance.  

To learn how to implement Meta Audience Network’s “Limited Data Use” flag, read the [Additional Meta AudienceNetwork steps](Additional-Meta-AudienceNetwork-steps).

## Custom Consent Logic
The following instructions apply if you are using your own or a third-party party consent mechanism. 

> [!IMPORTANT]  
> If you access Google demand through CAS, it’s critical that you review the [Google CMP requirements](https://support.google.com/adsense/answer/13554116) before you start the integration process.

> [!WARNING]  
> You must set the privacy options before creating the CAS Manager to disable the automatic CAS consent flow and advertising SDKs are initialized respecting the user's consent.
### Consent in GDPR and Other regions
CAS shares these set consent values via adapters to supported mediation partners.  

If the user consents to interest-based advertising, set the user consent `Accepted` flag:
```cpp
UCASMobileAds::SetUserConsentForAds(ECASUserConsentStatus::Accepted);
```
<img width="220" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/a11bb838-8ec4-4ad9-b89f-b9717aea82a2">

If the user does NOT consent to interest-based advertising, set the user consent `Denied` flag:
```cpp
UCASMobileAds::SetUserConsentForAds(ECASUserConsentStatus::Denied);
```

Once you set the consent value, CAS will continue to respect that value for the lifetime of your application or until the user consents to interest-based advertising.

### Multi-State Consumer privacy laws
California and Virginia laws may require you to display a “Do Not Sell or Share My Personal Information” link or provide other options to users located in those states to opt out of interest-based advertising. You must set a flag that indicates whether users in those states opt out of interest-based advertising or the sale or share of personal information for interest-based advertising.

If a user does NOT opt out of interest-based advertising, set the `OptInSale` flag: 
```cpp
UCASMobileAds::SetUserOptOutSaleForAds(ECASUserCCPAStatus::OptInSale);
```
<img width="221" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/4b53b137-7ce8-4115-8e82-0beb05cea161">

If a user does opt out of interest-based advertising, set the `OptOutSale` flag:
```cpp
UCASMobileAds::SetUserOptOutSaleForAds(ECASUserCCPAStatus::OptOutSale);
```
You do not need to set this flag for users who are outside California. If you do set this flag for such users, this will not impact how ads are served to them.

***
>  🔗 **Done! What’s Next?**  
> 
> - Improve ads targeting with [Targeting options](Targeting-options)