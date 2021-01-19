
## Setup for iOS
###  Configure WebDriverAgent 

* Register  bundle indentifier for webdriveragent with you organisation. Eg: ```com.[companyName].WebDriverAgent```
* Open WebDriverAgent project in Xcode. To find it please use the following path: ```/usr/local/lib/node_modules/appium/node_modules/appium-webdriveragent/WebDriverAgent.xcodeproj```
* Click on Project name at the left navigation (WebDriverAgent).
* Select Automatically Manage Signing for ```WebDriverAgentLib``` & ```WebDriverAgentRunner``` targets & then select your Development Team.
* To test the configuration, please run the following command in ```/usr/local/lib/node_modules/appium/node_modules/appium-webdriveragent``` directory.

```bash
xcodebuild -project WebDriverAgent.xcodeproj -scheme WebDriverAgentRunner -destination 'id=UDID' test 
```

> _NOTE: To run on simulator use .app file._

Link to the official documentation of [appium/appium-xcuitest-driver](https://github.com/appium/appium-xcuitest-driver/blob/master/docs/real-device-config.md).

## Setup for Android

* Set Environment Variables for Android **ANDROID_HOME** and **JAVA_HOME**.
* To diagnose & fix common Node, iOS and Android configuration related issues, please run ```appium-doctor``` in your project directory to resolve all the common dependency.


### Link to the Demo Applications are available here - [webdriverio/native-demo-app](https://github.com/webdriverio/native-demo-app/releases).
