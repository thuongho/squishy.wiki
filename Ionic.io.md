# Ionic.io

## Hook up with Ionic Platform
To connect the app to the Ionic platform, `ionic io init`. This assigns the app a unique app id and api key. You can also do this manually through the dashboard instead of the CLI.

## Adding Services
To use the module to interact with Ionic's services, install the Platform Web Client with `ionic add ionic-platform-web-client`

## Uploading
To use certain services like Deploy, Ionic View, and Package, that app needs to be uploaded to Ionic Platform with 

```ionic upload --note "some details about this upload"```

**Behind the Scene**
* First, we zip up the contents of your www directory.
* Then we check to see if you have already hooked your app up to Ionic Platform.
* If we didn't find an existing app id, we generate a new app id / api key for you.
* We then create a new "version" of your app code with a unique identifier and some meta-data like the note you provided.

## Authentication
Users are authenticated and assigned a UUID and tied directly to the app in which it was registered.

Example registering a user.

    var details = {
      'email': 'email@example.com',
      'password': 'secret'
    }

    // optionally passed custom data
    details.custom = {
      'wants_emails': true,
      'favoriteColor': 'blue',
      'website': 'http://ionic.io'
    };
    
    Ionic.Auth.signup(details).then(signupSuccess, signupFailure);

### Errors
* **required_email**: Missing E-mail field
* **required_password**: Missing Password field
* **conflict_email**: A User has already signed up with the supplied e-mail.
* **conflict_username**: A User has already signed up with the supplied username.
* **invalid_email**: The e-mail did not pass validation.

### Authenticate Users
Once users are registered, to authenticate use `Ionic.Auth.login(provider, settings, data).then(success, failure);` 
* **provider** can be _basic_ or _facebook_
* **settings** has only attribute _remember_ set to true or false
* **data** requires _email_ and _password_

Example Angular authentication code

     .controller('LoginCtrl', function($scope, $state) {
    
      var authProvider = 'basic';
      var authSettings = { 'remember': true };
    
      var loginDetails = {
        'email': 'user@example.com',
        'password': 'secret'
      };
    
      $scope.authSuccess = function() {
        // replace dash with the name of your main state
        $state.go('dash'); 
      };
    
      $scope.authFailure = function(errors) {
        for (var err in errors) {
          // check the error and provide an appropriate message
          // for your application
        }
      };
    
      $scope.login = function(provider) {
        Ionic.Auth.login(authProvider, authSettings, loginDetails)
          .then(authSuccess, authFailure);
      };
    })

### Useful Methods
    var user = Ionic.User.current();
    
    if (user.isAuthenticated()) {
      // the user is already signed in
    } else {
      // we need to show a login or sign up form
    }
    
    Ionic.Auth.logout();

