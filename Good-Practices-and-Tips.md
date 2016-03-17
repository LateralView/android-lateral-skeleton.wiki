## Good practices

* Please use new material design libraries to maintain compatibility with v21 pre-devices.
* Use styles and dimens to build your layouts.
* Include unit testing on your application, and use dependency injection to make more configurable tests.
* Every extra functionality on your activities or fragments include it on the Managers or Utils as appropriate. If there's no Manager or Utils that fits your function, be welcome to create a new class and push it to our skel.
* Place your app launcher icons on the mipmap folders, and the rest of the assets on the drawable folders.
* It's a good idea that you optimize your imports once in a while or when you finish a project. To do that go to "Code" menu tab on Android Studio and then click on "Reformat code...". Once the popup is shown select "Optimize imports" option and then click on "Run".
* Store release keys on the build.gradle file like this:
  
  ```
  signingConfigs {
      release {
          storeFile file("myapp.keystore")
          storePassword "password123"
          keyAlias "thekey"
          keyPassword "password789"
      }
  }
  ```

* Prefer Maven dependency resolution instead of importing jar files.

## Tips

* [Android Performance Tips](http://developer.android.com/intl/es/training/articles/perf-tips.html)