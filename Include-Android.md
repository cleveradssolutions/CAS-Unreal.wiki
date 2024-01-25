> :zap: Before you start  
> Make sure you have correctly [Project Setup](Home).

***

## Disable Unreal Engine's built-in AdMob support
The CAS plugin automatically performs all configurations for AdMob in mediation integration.  

Navigate to the `Editor > Project Settings > Platform > Android > Google Play Services` section and disable the option:
 - [ ] Include AdMob support for ads

Additionally, use the advertising management functions from CAS Mobile Ads, not the built-in functions for AdMob. 

> [!WARNING]  
> Be cautious, as some Blueprint Nodes have identical names: `Show Interstitial Ad`, `Show Ad Banner`.  
> You should exclusively use nodes from the CAS Mobile Ads category.

***
> 🔗 **Done! What’s Next?**  
>
> - Read about compliance with the [Google Plays Families Policy](Google-Plays-Families-Policy)
> - Make sure you are [Include iOS](Include-iOS) platform as well.