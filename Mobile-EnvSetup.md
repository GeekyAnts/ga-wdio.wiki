
## Setup for ios
###  Configure webdriveragent 

  * Register  bundle indentifier for webdriveragent with you organisation. <br>
 eg: <kbd>com.[companyName].WebDriverAgent</kbd>

 * Open WebDriverAgent project in xCode.<br>
To find it please use the following path :<kbd> /usr/local/lib/node_modules/appium/node_modules/appium-webdriveragent/WebDriverAgent.xcodeproj</kbd>

 * Click on Project name at the left navigation (WebDriverAgent)
 * Select Automatically manage signing for <kbd>WebDriverAgentLib</kbd> & <kbd>WebDriverAgentRunner</kbd> targets and  then select your Development Team.

To test the configuration run following command in <kbd>/usr/local/lib/node_modules/appium/node_modules/appium-webdriveragent</kbd> directory 
``` 
xcodebuild -project WebDriverAgent.xcodeproj -scheme WebDriverAgentRunner -destination 'id=UDID' test 
```
NOTE: To run on simulator use .app file.

Link to official documentation  https://github.com/appium/appium-xcuitest-driver/blob/master/docs/real-device-config.md

## Setup for Android

Set Environment Variables for android ANDROID_HOME and JAVA_HOME

To diagnose and fix common Node, iOS and Android configuration issues before starting Appium server run ```appium-doctor``` in the project directory.




 ### Link to the demo application
 - https://github.com/webdriverio/native-demo-app/releases
