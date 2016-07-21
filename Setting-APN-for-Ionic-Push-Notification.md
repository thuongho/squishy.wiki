# Getting APN to play nice with Ionic App

## iOS
Must be done on a mac and have an Apple developer account.

### Generate SSL Certificate
Generate a certificate signing request file so that it can be used to authenticate the creation of an SSL certificate

1. Launch **Keychain Access**
2. In Menu bar: **KeyChain Access** > **Certificate Assistant** > **Request a Certificate From a Certificate Authority...**
3. Choose **User Email Address**: (Your Apple Dev Email)
4. **Common Name**: _PartySquasher_
5. Select **Saved to disk**
6. Continue button
7. **Save As**: _PartySquasher.certSigningRequest_

### Create App ID
iOS apps require a custom iOS App ID. In the case of Party Squasher, we are going to use the name _com.bluefox.partysquasher_.

1. Log into iOS Dev Center and go to **Certificates, Identifiers and Profiles** > **Identifiers** > **App IDs**
2. Click the "**+**" button
3. **App ID Description/Name**: _PartySquasher_
4. **Explicit App ID/Bundle ID**: _com.bluefox.PartySquasher_
5. **App Services**: check **Push Notification**
6. Continue > Register > Done
7. Open config.xml and update `id="com.bluefox.partysquasher"`

### Configure the App ID
Configure the App ID to send Push Notifications

1. In iOS Dev Center, look under **Certificates, Identifiers and Profiles** > **Identifiers** > **App IDs**
2. PartySquasher should show up now in the list, expand it, and click Edit button
3. Under **Development SSL Certificate**, click **Create Certificate** button 
4. Click **Choose File...** button and find **PartySquasher.certSigningRequest**
4. Download the **aps_development.cer**
5. Double click the **aps_development.cer** and it will be install in keychain
6. Go to **Keychain Access** > **login** > **My Certificates**
7. Right click **Apple Development IOS Push Services: com.bluefox.PartySquasher** certificate and choose **Export**
8. **Save As**: _PartySquasherCert.p12_ (the .p12 can be excluded or entered)
9. Enter a secure password and confirm the password
10. Enter OSX password to allow the operation

### Provisioning Profile
A provisioning profile authenticates the devices to run the app.

1. Go to iOS Dev Center and navigate to **Provisioning Profiles/Development** > **Development**
2. Click "**+**" button
3. Check **iOS App Development** and Continue
4. Choose **PartySquasher** App ID from list
5. Choose appropriate Dev name and testing devices
6. **Profile Name**: _PartySquasher Development_
7. Download the **PartySquasher_Development.mobileprovision** profile
8. Double click the profile to install the it (Xcode may open)

### Ionic.io
Ionic.io needs the push certificate PartySquasherCert to send push notifications

1. Log into [Ionic.io](https://apps.ionic.io/login) with **devops@partysquasher.com**
2. Choose **partysquasher** app
3. **Settings** > **Certificates** > **partysquasher** > EDIT
4. **Push Notifications Service**
5. Choose **PartySquasherCert.p12**
6. Enter secure password that was chosen before
7. Save

### Testing through Postman
**Headers**

* Content-Type: application/json
* Authorization: Bearer IONIC_APP_API_TOKEN

**Body**

{
    "tokens": ["DEVICE_TOKEN"],
    "profile": "partysquasher",
    "notification": {
        "message": "Party Squasher Alerts!!!"
    }
}

**URL**

* POST https://api.ionic.io/push/notifications
* GET https://api.ionic.io/push/notifications/(message-uuid)/messages

**Note**: _DEVICE_TOKEN is generated from .run in app.js_

***

### Useful links
* [The Complete Ionic Push Notifications Guide - Devdactic.com](https://devdactic.com/ionic-push-notifications-guide/)
* Updated: [Ionic iOS push notification setup](http://docs.ionic.io/docs/ios-push-profiles)
* [Ionic iOS push notification setup](http://docs.ionic.io/v1.0/docs/push-ios-setup) (has unsupported CLI)
* [Full Setup both iOS/Android](http://docs.ionic.io/v2.0.0-beta/docs/push-full-setup)
* [Ionic.io Security Profile](http://docs.ionic.io/v2.0.0-beta/docs/security-profiles)
* [Push error codes](http://docs.ionic.io/docs/push-error-codes)
* [Codova push plugin](http://ngcordova.com/docs/plugins/pushNotificationsV5/)
* [Sending Push Notifications](http://docs.ionic.io/docs/push-sending-push)