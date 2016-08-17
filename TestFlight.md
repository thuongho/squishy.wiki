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

# TestFlight
1. Open the project in Xcode
2. Highlight PartySquasher in the left pane and make sure **Bundle Identifier** is **com.bluefox.PartySquasher**, **Team** is **Bluefox Content**, and a valid iOS Dev profile. May need to reset.
* **Product > Archive**
* Highlight **PartySquasher** archive and click **Upload to App Store...**
* Choose **Bluefox Content** under the iTunes Account user

### References
* iTunes Connect Dev Guide - [Setting Up User Accounts](https://developer.apple.com/library/ios/documentation/LanguagesUtilities/Conceptual/iTunesConnect_Guide/Chapters/SettingUpUserAccounts.html)