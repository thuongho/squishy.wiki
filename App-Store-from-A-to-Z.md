## iOS Certificates
You will need to set up digital certificates to develop and distribute iOS apps. To install your app on a development device or submit it to the App Store, it must first be signed with an Apple-issued certificate. Certificates allow the system to identify who signed the app.

### Request Certificates with Xcode
Xcode is the easiest way to request certificates. Connect your device to your Mac and click Use for Development in Xcode's Organizer window. Sign in with the Apple ID associated with your iOS Developer Program membership and Xcode will automatically generate your certificates.

* Launch Xcode > Xcode > Preferences
* Click "+" button and add your developer account
* Highlight the developer account > highlight the correct role (Admin) > click View Details... button
* Click Create button under iOS Distribution
* Done
* iPhone Distribution is now added to your keychain access
* iOS Distribution is also added to developer.apple.com

## App IDs
An App ID is a string that defines both a keychain identity and a set of apps you are developing. Its primary use is as part of a provisioning profile; it specifies which apps are authorized by the profile to be signed and launched.

### Register App IDs
Team agents and admins can manually register App IDs and create App IDs Certificates.

* Navigate to developer.apple.com
* Certificates, Identifiers & Profiles > Highlight App IDs under Identifiers > Click the "+" button
* App ID Description Name: Party Squasher
* Explicit App ID Bundle ID: io.bluefox.PartySquasher
* Check Push Notifications 
* Continue > Register > Done

## iOS Provisioning Profiles
Provisioning profiles allow you to install apps onto your iOS devices. A provisioning profile includes signing certificates, device identifiers, and an App ID. Development provisioning profiles are used to build and install versions of your app during the development cycle, while distribution provisioning profiles are used to submit your apps to the App Store and distribute them to beta testers.

### Generate Provisioning Profiles with Xcode
Xcode is the easiest way to create an iOS provisioning profile. Connect your device to your Mac and click Use for Development in Xcode's Organizer window. Sign in with the Apple ID associated with your iOS Developer Program membership and Xcode will generate a provisioning profile containing your certificate and device identifier.

* Xcode > Preferences > Account > View Details
* If Party Squasher Provisioning Profile is not there, then follow the steps below to create one manually
* if it is there, may need to download the provisioning profiles

### Generate Provisioning Profiles Manually (Alternative)
Team agents and admins can manually generate profiles.

* Navigate to developer.apple.com
* Certificates, Identifiers & Profiles > Highlight All under Provisioning Profiles > Click the "+" button
* Check App Store under Distribution
* App ID: Party Squasher io.bluefox.PartySquasher
* Select certificates: BlueFox, Inc
* Profile Name: Party Squasher

**NOTE**: This step is most likely not needed. Use Xcode to create this profile. This step causes a provisioning profile collision with Xcode. Might get the error 
    Failed to locate or generate matching signing assets: 
         Your account already has a valid iOS Distribution certificate...

## iTunes Connect
1. Log into [iTunes Connect](itunesconnect.apple.com)
2. Click My Apps
3. Click "+" sign and choose New App
4. Select iOS
5. Name: Party Squasher
6. Choose Primary Language
7. Bundle ID: select PartySquasher - io.bluefox.PartySquasher from drop down
8. SKU: io.bluefox.PartySquasher
9. Create
10. Build the app in Xcode before filling out the rest of the information

## Xcode Build
1. Go to root of project in terminal and type `ionic build ios --release`. It should show BUILD SUCCEED.
2. Open platforms/ios/PartySquasher.xcodeproj in Xcode
3. Highlight PartySquasher in the left pane and make sure **Bundle Identifier** is **io.bluefox.PartySquasher**, **Team** is **Company Apple Dev**, and a valid iOS Dev profile. May need to reset.
4. **Product > Scheme > Edit Scheme**
5. Select Archive Release and make sure Build Configuration is on Release
6. Select Generic iOS Device 
7. Product > Archive
8. Highlight **PartySquasher** archive and click **Upload to App Store...**
9. Choose **Company Apple Dev** under the iTunes Account user
10. Choose the app and click Upload
11. It may take up to 20 min for the app to process in iTunes Connect. Check under Activity tab in iTunes Connect.

## App Information
* Navigate to iTunes Connect > My Apps > PartySquasher
* Privacy Policy URL: https://www.partysquasher.com/privacy/
* Primary Language: English
* Category: Lifestyle, Utilities

## Pricing and Availability
* Price: USD 0
* Availability: US & Canada
* Volume Purchase Program: Available with no discount

## Submit for Review
* Click 1.0 Prepare for Submission
* Create video of how to use the app 15 sec minimum and 30 sec max ([video guide](https://itunespartner.apple.com/en/apps/videos))
* Video must be 1920x1080 resolution for 5.5 (iphone 6 plus) screen or 750x1334 for 4.7 (iphone 6) screen
* Drag that video into App preview and screenshot section
* Minimum is 1 screenshot: 2048x2732 (ipad), 1242x2208px (iphone 6 plus) and/or 750x1334px (iphone 6)
* Description: get from partysquasher.com
* Click the "+" button under Build and add the build that was uploaded by Xcode
* App Icon: no round corners, min 72dpi, 1024 by 1024 pixels
* Rating is all none
* App Review Info: look at old app

### Links
* [Ionic - Publishing Your App](http://ionicframework.com/docs/guide/publishing.html)
* [App Distribution Workflows](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/Introduction/Introduction.html)