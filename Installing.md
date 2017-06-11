To install AlexaPi-Windows:
* [Register at Amazon](https://github.com/alexa-pi/AlexaPi/wiki/Installation#1-register-at-amazon)
* Download this repo (with git for Windows or with the [ZIP package](https://github.com/alexa-pi/AlexaPi-Windows/archive/master.zip))
* Install [dependencies](https://github.com/alexa-pi/AlexaPi-Windows#dependencies)
* Run src/scripts/setup.bat
1. The install script will download and install Python dependencies (press any key to continue when finished)
2. Setup your Amazon keys in the src/config.yaml file:
```
# Amazon Alexa settings
alexa:
  Client_ID: ""
  Client_Secret: ""
  Device_Type_ID: ""
  Security_Profile_Description: ""
  Security_Profile_ID: ""
  refresh_token: 
```
3. Press any key to continue
4. Go to http://`<yourlocalip>`:5050 or http://localhost:5050 and authorize the Amazon API
5. Close the window when finished

And that's all!

To run, start **start.bat**
If it's not working, please start **debug.bat** and copy/paste the log in a new issue.