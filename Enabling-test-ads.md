This guide explains how to enable test ads in your ads integration. It's important to enable test ads during development so that you can click on them without charging CAS advertisers.

> [!IMPORTANT]  
> We strongly suggest that you enable test ads mode when you validate the integration.  If you click on too many ads without being in test mode, you risk your account being flagged for invalid activity.

There are two ways to get test ads:
- [Enable test ad mode](#enable-test-ad-mode) for all devices.
- [Set device ids to test ad](#enable-test-devices).

Ads with Test Ads mode are safe to click. Requests, impressions, and clicks on test ads will not show up in your account's reports.  
Test full-screen ads displays details of CAS integration and tips for solving errors. Go to the Mediation Adapters section to make sure that the advertising networks you want are integrated correctly.

<img height="500" alt="image" src="https://github.com/cleveradssolutions/CAS-Unity/assets/22005013/47b5b555-92d3-4977-b802-37ac39df1d84">
<img height="500" alt="image" src="https://github.com/cleveradssolutions/CAS-Unity/assets/22005013/16362c7c-9fe9-4217-82db-b669b99c6818">

## Enable test ad mode
The quickest way to enable testing is to use test ad mode. The test ad mode are not associated with your CAS account, so there's no risk of your account generating invalid traffic when using these test ad mode.

1. In your Unity project, navigate to `Edit > Project Settings > Plugins > CAS.AI Config - [Platform]` to create and modify default settings for each native platform.
2. Enable Test Ad mode.
3. Use any no empty Manager ID. For example `demo` or your CAS Manager ID.

<img width="650" alt="image" src="https://github.com/cleveradssolutions/CAS-Unreal/assets/22005013/6fdbc99f-1717-4a6f-b5aa-3c54b6b78ae1">

> [!WARNING]  
> Make sure you disable test ad mode and replace test App ID with your own ad CAS ID before publishing your app!
## Enable test devices
If you want to do more rigorous testing with production-looking ads, you can now configure your device as a test device and use your own manager id. Test devices can either be added programmatically.

Follow the steps below to add your device as a test device.
1. Run an app configured with the CAS on device.
2. Check the console or logcat output for a message that looks like this:
```
To get test ads on this device, set "12345678901234567890123456789012"
```
3. Copy your alphanumeric test device ID to your clipboard.
4. Modify project settings to set the test device ID.

> [!NOTE]  
> Be sure to remove the test devices before you release your app.

5. Re-run your app. 
6. Well done, ads on this device are safe to click. Requests, impressions, and clicks on ads in test mode will not show up in your account's reports.

***
>  🔗 **Done! What’s Next?**  
>
> - Follow the instructions below to implement Ad Formats:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)