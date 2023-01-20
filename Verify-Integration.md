## Validate integration
The CAS SDK provides an easy way to verify that you’ve successfully integrated any additional adapters; it also makes sure all required dependencies and frameworks were added for the various mediated ad networks.
After you have finished your integration, call the following static method and confirm that all networks you have implemented are marked as VERIFIED:

![2023-01-20-23-41-16_CASDemoWidget](https://user-images.githubusercontent.com/9094898/213797830-7553a368-9573-4e37-92f8-1e7be5b4913c.png)
```cpp
UCAS::Get(this)->GetGeneralInterface()->ValidateIntegration();
```

Find log information by tag: **CASIntegrationHelper**

Once you’ve successfully verified your integration, please remember to remove the integration helper from your code.

The Integration Helper tool reviews everything, including ad networks you may have intentionally chosen NOT to include in your application. These will appear as MISSING and there is no reason for concern. In the case the ad network’s integration has not been completed successfully, it will be marked as NOT VERIFIED.

## Don’t forget to implement app-ads.txt
For both iOS and Android integrations, we encourage our partners to adopt this file and help us combat ad fraud.
Read detailed instructions on [how to create and upload your app-ads.txt file](https://github.com/cleveradssolutions/App-ads.txt#cleveradssolutions-app-adstxt).