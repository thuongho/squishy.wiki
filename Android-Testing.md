# Testing the app on an Android device

To install and test the app on an Android device, the device must enable usb to plugin. This allows to debug the app while plugged in as well as install self signed apks.

**Access Developer options on an Android**

1. Go into the settings menu 
2. Find the build number
3. Tap the build number 7 times to access developer options 
4. Enable usb to plugin. 

**Installing the app on an Android**

1. Plug a USB into the device
2. Open Terminal or Shell and run `ionic run android`
3. ionic will handle installing the app onto the device

**Inspecting the app with Chrome debug**

1. Open a chrome browser 
2. type `chrome://inspect/#devices` in the address bar 
3. View the devices that Chrome has detected
4. Click inspect

### Prerequisite
* You need to install [Node.js](https://nodejs.org/) on your computer
* Use Node.js package manager (NPM) to install [Ionic](http://ionicframework.com/getting-started/)
* If under the platforms folder, android is not there, run `ionic platform add android` in Terminal/Shell

### Android on a Mac
* [Running Apps on Device Setup](https://developer.android.com/studio/run/device.html)
* [Android Studio](https://developer.android.com/studio/install.html)
* [Java for OSX 2015](https://support.apple.com/kb/DL1572?viewlocale=en_US&locale=en_US)* (might need to find suitable version)
* [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)

### Android on a Mac without Android Studio
* Navigate to [https://developer.android.com/studio/index.html](https://developer.android.com/studio/index.html)
* Scroll to **Get just the command line tools** and download the **android-sdk** for Mac OS X
* Unzip the file and place it somewhere (i.e. Projects folder)
* Open .bash_profile or .zshrc and add ```export PATH=${PATH}:/Users/(mac-user-name)/(your-folder-from-above)/android-sdk-macosx/tools```
* In terminal run `android` to launch Android SDK Manager
* Install the desired SDKs