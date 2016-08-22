# Minify the App
This app is using the [cordova-uglify](https://github.com/rossmartin/cordova-uglify) hook. This cordova hook allows you to uglify or minify your apps JavaScript and CSS. It is using UglifyJS2 for JavaScript compression and clean-css to minify CSS. The hook also supports compressing your apps images using imagemin.

* `cordova prepare ios --release` to minify for production ios. 
* `cordova prepare android --release` to minify for production android.

Running `ionic build ios --release` also works the same.