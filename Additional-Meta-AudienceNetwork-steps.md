> :zap: Before you start  
> Make sure you have correctly [Configuring SDK](Configuring-SDK).
***
## Data Processing Options for US Users
Meta Audience Network Data Processing Options for US Users Limited Data Use is a data processing option that gives you more control over how your data is used in Meta’s systems and better supports your compliance efforts with various US state privacy regulations. To utilize this feature, you must proactively enable Limited Data Use.  
Visit [Meta’s developer documentation](https://developers.facebook.com/docs/marketing-apis/data-processing-options) for details.

Set native the `setDataProcessingOptions` flag values:
- `ECASUserCCPAStatus::OptInSale` (`[]` empty) - To explicitly not enable Limited Data Use (LDU) mode
- `ECASUserCCPAStatus::OptOutSale` (`['LDU'], 0, 0`) - To enable LDU mode using geolocation
- `ECASUserCCPAStatus::Undefined` - Do nothing
```cpp
UCASMobileAds::SetMetaDataProcessingOptions(ECASUserCCPAStatus::OptInSale);
```
<img width="220" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/919c2064-ef61-424d-95de-b80a33dfbd40">

> [!NOTE]  
> Flag will be applied before CAS Initialization only.


***
> 🔗 **Done! What’s Next?**  
> 
> - Include [Android](Include-Android) and [iOS](Include-iOS) platforms.