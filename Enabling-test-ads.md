## Enabling test ads

The quickest way to enable testing is to use test ad mode. The test ad mode are not associated with your CAS account, so there's no risk of your account generating invalid traffic when using these test ad mode.

> ⚠️ Key Point: Make sure you disable test ad mode and replace test manager ID with your own ad manager ID before publishing your app!

The easiest way to load test ads is to check `TestAds` option in `Project Settings > Clever Ads Solutions` under `Debug` category.

![2023-01-21-20-44-20_CASPluginProject_-_Unreal_Editor](https://user-images.githubusercontent.com/9094898/213878531-a39e70ee-c39f-4fa6-a9e2-8f108af7e634.png)

## Enable test devices
If you want to do more rigorous testing with production-looking ads, you can now configure your device as a test device and use your own manager id.

Follow the steps below to add your device as a test device.

1. Run an app configured with the CAS on device.

2. Check the logcat or IOS logs output for a message that looks like this: 
   
   `To get test ads on this device, set "12345678901234567890123456789012"`

3. Copy your alphanumeric test device ID to your clipboard.

4. Open `Project Settings > Clever Ads Solutions` and add your device ID to **Test Devices** list under `Debug` category.

![image](https://user-images.githubusercontent.com/9094898/216821068-9346f4f5-2e1e-45dc-8c6b-a8e2c0113272.png)

Re-run your app.
Well done, ads on this device are safe to click. Requests, impressions, and clicks on ads in test mode will not show up in your account's reports.