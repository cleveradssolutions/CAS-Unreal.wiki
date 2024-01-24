> [!WARNING]
> Wiki documentation is being updated.

When you use the CAS SDK, Clever Ads Solutions requires you to correctly set flags that indicate whether users located in certain geographic areas, including in the European Union, European Economic Area, United Kingdom, and Switzerland (collectively, the "European Countries"), have provided opt-in consent for the collection and use of personal data for interest-based advertising. CAS also requires you to set flags indicating whether users are in an age-restricted category or if California users have opted out of sale of their information.

A detailed article on the use of user data can be found in the [Privacy Policy](https://cleveradssolutions.com/privacy-policy).

> ⚠️ We recommend to set Privacy Settings before initializing CAS Framework.

## Prohibition on Personal Information from Children

Publishers may designate all inventory within their applications as being child-directed or as COPPA-applicable though our UI. Publishers who have knowledge of specific individuals as being COPPA-applicable should make use of the API discussed below to inform CAS and all downstream consumers of this information.

> ❕Read more about [Children’s Online Privacy Protection Act (COPPA)](https://www.ftc.gov/tips-advice/business-center/privacy-and-security/children%27s-privacy)

> ❕Please remember that CAS tools are designed to facilitate compliance and do not relieve any particular publisher of its obligations under the law.

![2023-01-20-19-01-37_CASPrivacyWidget](https://user-images.githubusercontent.com/9094898/213730768-7edefecf-bb53-4a50-b7f5-7e370a581a48.png)
```cpp
UCAS::Get(this)->GetGeneralInterface()->SetTaggedAudience(ECASChildrenAudience::Children);
```

It also allows application to comply with the Google Play Families Policy requirements:
* Ads displayed to those users do not involve interest-based advertising or remarketing;
* Ads displayed to those users present content that is appropriate for children;
* Ads displayed to those users follow the Families ad format requirements;
* Compliance with all applicable legal regulations and industry standards relating to advertising to children.

If your app's target age groups include both children and older audiences, any ads that may be shown to children must comply with Google Play's Families Ads Program.
A neutral age screen must be implemented so that any ads not suitable for children are only shown to older audiences.
A neutral age screen is a mechanism to verify a user's age in a way that doesn't encourage them to falsify their age and gain access to areas of your app that aren't designed for children, for example, an age gate.

## Consent Flags in GDPR and Other Regions
The following instructions apply if you are using your own or a third-party party consent mechanism.

![2023-01-20-19-01-50_CASPrivacyWidget](https://user-images.githubusercontent.com/9094898/213742860-838013d0-e9c7-4367-b0d5-f3338a1b98d6.png)
```cpp
UCAS::Get(this)->GetGeneralInterface()->SetUserConsent(ECASUserConsentStatus::Accepted);
```

Once you set the consent value, CAS will continue to respect that value for the lifetime of your application or until the user consents to interest-based advertising.

## California Consumer Privacy Act
California law may require you to display a “Do Not Sell My Personal Information” link or provide other options to users located in the State of California. If so, you must set a flag that indicates whether a California-based user has opted out of interest-based advertising.

![2023-01-20-19-01-27_CASPrivacyWidget](https://user-images.githubusercontent.com/9094898/213743015-4f850351-b78d-4bdb-b2d5-ac8f6174cc10.png)
```cpp
UCAS::Get(this)->GetGeneralInterface()->SetCCPAStatus(ECASUserCCPAStatus::OptInSale);
```

You do not need to set this flag for users who are outside California. If you do set this flag for such users, this will not impact how ads are served to them.

CAS supports your handling of CCPA opt-out values on behalf of supported mediation partners. CAS shares these set consent values via adapters.
For those networks on whose behalf CAS does not support your handling of CCPA opt-out values, you must work directly with the network to determine any support those networks may provide for purposes of your obligations for CCPA compliance.

### Meta Audience Network Data Processing Options for Users in California
To learn how to implement Meta Audience Network’s “Limited Data Use” flag, read the [Additional Meta AudienceNetwork steps](https://github.com/cleveradssolutions/CAS-Android/wiki/Additional-Meta-AudienceNetwork-steps).