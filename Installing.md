# Installation

* [Register at Amazon](https://github.com/alexa-pi/AlexaPi/wiki/Installation#1-register-at-amazon)
* Install [dependencies](https://github.com/alexa-pi/AlexaPi-Windows#dependencies)

You have now two option:

## Install with AlexaPiWrapper

* Download and install [the latest version of AlexaPiWrapper](https://github.com/EmerickH/AlexaPiWrapper/releases/latest)
* Run AlexaPiWrapper **as administrator!**
* Wait for downloading and unzipping
* When the install script appears, follow the instructions (see [below](#setup-script))
* Done!
To stop AlexaPi, right click on the Alexa icon on the taskbar and choose **Exit**

## Install manually

* Download this repo (with git for Windows or with the [ZIP package](https://github.com/alexa-pi/AlexaPi-Windows/archive/master.zip))
* Run src/scripts/setup.bat (see [below](#setup-script))
To run, start **start.bat**
If it's not working, please start **debug.bat** and copy/paste the log in a new issue.

# Setup script
1. The install script will download and install Python dependencies (press any key to continue when finished)
2. Modify the src/config.yaml file to add your Amazon keys :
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
4. Go to http://`<yourlocalip>`:5050 or http://localhost:5050 on your favorite browser and authorize the Amazon API
5. Close the window when finished