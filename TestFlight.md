## Production Push SSL
If the App ID hasn't been created in the Apple Dev center, then follow the guide [Setting APN for Ionic Push Notification](https://github.com/bluefoxio/party_squasher_ionic/wiki/Setting-APN-for-Ionic-Push-Notification) up to **Configure the App ID**

### Configure the App ID
1. Navigate to [Apple Developer Center](https://developer.apple.com/account/ios/identifier/bundle) > Certificates, Identifiers & Profiles
2. Identifiers > App IDs > highlight **PartySquasher** and expand
3. Click **Edit** button
4. Look for Production SSL Certificate under push notification
5. Click **Create Certificate...** button
6. Choose **PartySquasher.certSigningRequest**
7. Download **aps.cer**
8. Double click the **aps.cer** and it will install in keychain
9. Go to Keychain **Access > login > My Certificates**
10. Right click **Apple Push Services: com.bluefox.PartySquasher** certificate and choose **Export**
11. **Save As**: _PartySquasherCert.p12_ (the .p12 can be excluded or entered)
12. Enter a secure password and confirm the password
13. Enter OSX password to allow the operation

### Provisioning Profile
A provisioning profile authenticates the devices to run the app.

1. Go to iOS Dev Center and navigate to **Provisioning Profiles/Development > Distribution**
2. Click "**+**" button
3. Check **Ad Hoc** under **Distribution** and **Continue**
4. Choose **PartySquasher** App ID from list
5. Select **Bluefox Content** and **Continue**
6. Select devices 
7. **Profile Name**: _PartySquasher TestFlight_
8. Download the **PartySquasher_TestFlight.mobileprovision** profile
9. Double click the profile to install the it (Xcode may open)

**NOTE**: This step is created by XCode

## iTunes Connect User
The agent, organization lead, or admin must give you permission in iTunes Connect in order for you to use iTunes Connect.

1. Agent or admin signs into Apple Developer Account
2. Click on iTunes Connect from left side menu
3. Click on **Users and Roles**
4. Enter users' info
5. Select Admin

## Add iTunes Account in Xcode
If your iTunes Connect account is already added, you can skip this step

1. **Xcode > Preferences... > Accounts** 
2. Click the "**+**" button > **Add Apple ID...**
3. Sign in with your iTunes Connect account

## iTunes Connect
1. Log into [iTunes Connect](itunesconnect.apple.com)
2. Click My Apps
3. Click "+" sign and choose New App
4. Select iOS
5. Name: Party Squasher
6. Choose Primary Language
7. Bundle ID: select App - com.domain.App from drop down
8. SKU: com.domain.App
9. Create
10. Build the app in Xcode before filling out the rest of the information

## Xcode Build
1. Go to root of project in terminal and type `ionic build ios --release`. It should show BUILD SUCCEED.
2. Open platforms/ios/PartySquasher.xcodeproj in Xcode
3. Highlight PartySquasher in the left pane and make sure **Bundle Identifier** is **com.bluefox.PartySquasher**, **Team** is **Bluefox Content**, and a valid iOS Dev profile. May need to reset.
4. **Product > Scheme > Edit Scheme**
5. Select Archive Release and make sure Build Configuration is on Release
6. Select Generic iOS Device 
7. Product > Archive
8. Highlight **PartySquasher** archive and click **Upload to App Store...**
9. Choose **Bluefox Content** under the iTunes Account user
10. Choose the app and click Next
11. It may take up to 20 min for the app to process in iTunes Connect

## TestFlight
Go back into the iTunes Connect app

App Store:

* Privacy Policy URL: https://www.partysquasher.com/privacy/
* Primary Language: English
* Category: Lifestyle, Utilities
* Click TestFlight link

TestFlight:

1. Feedback Email: support@partysquasher.com
2. Marketing URL: 
3. Privacy Policy URL: https://www.partysquasher.com/privacy/
4. Click Save
5. External Testing > Add Build to Test > Choose Version > Next
6. What to Test
7. Beta App Description: get it from the partysquasher.com website's link to download the app from app store.
8. Next
9. The internal person to contact for Beta App Review and demo account
10. Short blurb for review notes: Please note that there is a physical hardware product needed to pair with the app for account creation. We have already paired the device with the demo account. The device is located in our Sunnyvale office. Should the device not yield any data, please contact us for hardware troubleshooting or for more details.
11. Export Compliance: No cryptography and add `<key>ITSAppUsesNonExemptEncryption</key><false/>` to info.plist
12. Add External Testers 

## Errors
* Failed to locate or generate matching signing assets: Your account already has a valid iOS Distribution certificate...

Fix:
 
* Xcode > Preferences > Accounts
* Remove your account and add it again
* Highlight your account and click View Details... button
* Highlight one of the provisioning profiles and right click Show in Finder
* Delete all the provisioning profiles in the finder window
* Redownload the provisioning profile

### References
* iTunes Connect Dev Guide - [Setting Up User Accounts](https://developer.apple.com/library/ios/documentation/LanguagesUtilities/Conceptual/iTunesConnect_Guide/Chapters/SettingUpUserAccounts.html)
* Ionic [Publishing Your App](http://ionicframework.com/docs/guide/publishing.html)