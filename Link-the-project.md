To link your project with the mediation settings, you need to have a registered account and an application in the CAS system.

> ⭐ Note: If you haven't created an CAS account and registered the app yet, now's a great time to do so.

If you just want to experiment or test the SDK, you can skip link your project.

Sign In https://cleveradssolutions.com/.
Select the Applications section on the right panel.
Click the plus(+) button and follow the instructions on the form. It may take up to 30 minutes to register the app in the CAS system.
After the registration completed, click the Action button in the row of your application
image

![151503585-130afafa-b02c-47d4-ae72-ee9bce7855ce](https://user-images.githubusercontent.com/9094898/213787841-ddf4851a-5422-442c-a02f-217e241bc6bc.png)

## Add CAS settings resources
CAS uses a mediation configuration caching system to handle unexpected situations.

1. Click Download CAS settings button.
2. A `cas_settings[settings_id].json` file will be downloaded.
3. Move your config file into the `Project/Config/`. 
4. Go to `Project Settings > Clever Ads Solutions` and set a relative path to downloaded config files.

![2023-01-20-23-49-24_CASPluginProject_-_Unreal_Editor](https://user-images.githubusercontent.com/9094898/213792877-81874796-872d-43b1-ad2a-11834c8f34a0.png)

> ⚠️ Make sure gray `File ID` fields shows correct `[settings_id]`, which is a part of config file name. Otherwise the plugin won't initialize properly.

### What do you need to know about this config file?
* The CAS config file contains unique, but non-secret identifiers for your project.
* The configuration file is updated frequently, so we recommend that you regularly download the latest file for each new release.
* Please do not change the name of the file. Make sure the config file name is not appended with additional characters, like `(2)`.
* The `[settings_id]` is the internal unique identifier of the resource.
* If you have multiple CAS manager IDs in your project, you must associate each CAS ID with a registered app in the CAS console so that each app can have its own `cas_settings[settings_id].json` file.