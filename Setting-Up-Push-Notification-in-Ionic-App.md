## Initialization
The push notification service must be initialize with Ionic Platform Web Client.

    var push = new Ionic.Push({
        "debug": true,
        "onNotification": function (notification) {
          var _payload = notification.payload;
          console.log('ionic notification and _payload', notification, _payload);
        },
        "onRegister": function (data) {
          console.log('register token and data', data, data.token);
        },
        "pluginConfig": {
          "ios": {
            "badge": true,
            "sound": true,
            "alert": true,
            "clearBadge": true
          },
          "android": {
            "iconColor": "#FB00FE"
          }
        }
      });

* `push = new Ionic.Push()`: This is instantiating the push service. 
* "debug": Should the service operate in debug mode?
* "onNotification": This function will be called when your device receives a notification, and provided with the notification object received.
* "onRegister": This function will be called upon successful registration of your device, and provided with a data argument that contains a token string with your device token.
* pluginConfig: options that are used with the PhoneGap Push Plugin. [More supported options.](https://github.com/phonegap/phonegap-plugin-push#pushnotificationinitoptions)

## Registration
In order for the device to generate a token and receive push notifications, the `push` class needs to call `register()`. 

      push.register(function (pushToken) {
        console.log("Device token:", pushToken.token);
        push.saveToken(token); // persist the token in the Ionic Platform
      });

* The code can be place anywhere, but best practice to be either on startup or when the user logs in
* `push.register`: This function will generate your device's token and register with GCM or APN to receive push notifications

## Unregistration
To unregister a device for notifications `push.unregister()`

## Integrating with Ionic User
The `push.register(callback)` saves the device token with authenticated & current Ionic User. 
* To NOT save the token with the user, pass in the option `push.saveToken(token, {'ignore_user': true});`

## Doing it the Angular Way
Include the library

    angular.module('starter', ['ionic','ionic.service.core', 'ionic.service.push'])

Inject `$ionicPush` into a controller
    
    .controller('DashCtrl', function($scope, $ionicPush, $ionicPlatform)

Initialize the service and register your device

    $ionicPlatform.ready(function() {
      $ionicPush.init({
        "debug": true,
        "onNotification": function(notification) {
          var payload = notification.payload;
          console.log(notification, payload);
        },
        "onRegister": function(data) {
          console.log(data.token);
        }
      });

      $ionicPush.register();
    });