Here we introduce you some libraries that you might find helpful for different situations on the process of building an Android app.

## Butter Knife 

[Butter Knife](http://jakewharton.github.io/butterknife/) it's a library for field and method binding for Android views which uses annotation processing to generate boilerplate code for you. See it on [Github] (https://github.com/JakeWharton/butterknife)

## Dagger 2

Dagger 2 helps us to implement dependency injection in our code. This new version of Dagger is a fork from the version 1, that's now being developed by Google. See it on [Github](https://github.com/google/dagger)

## SimpleRESTClientHandler

SimpleRESTClientHandler is a library built by [@julianfalcionelli](https://github.com/julianfalcionelli) that let us make simple request to a REST API using Volley and Gson to parse responses to your models. See it on [Github](https://github.com/julianfalcionelli/SimpleRESTClientHandler)

## Image Loading and caching
We recommend to use Glide or Fresco for image loading and caching.
[Glide] (https://github.com/bumptech/glide) requires less work than [Fresco] (http://frescolib.org/docs/index.html#_), but this latter is more performant.

## Other useful libraries
- [Calligraphy] (https://github.com/chrisjenx/Calligraphy) Simple implementation to use custom fonts on your project.
- [AndroidSwipeLayout] (https://github.com/daimajia/AndroidSwipeLayout) Easy way to implments android swipe gestures on layouts.

## Good practices

* Please use new material design libraries to maintain compatibility with old devices.
* Use styles and dimens to build your layouts.
* Include unit testing on your application, and use dependency injection to make more configurable tests.
* Every extra functionality on your activities or fragments include it on the Managers or Utils as appropriate. If there's no Manager or Utils that fits your function, be welcome to create a new class and push it to our skel.
* Place your app launcher icons on the mipmap folders, and the rest of the assets on the drawable folders.
* It's a good idea that you optimize your imports once in a while or when you finish a project. To do that go to "Code" menu tab on Android Studio and then click on "Reformat code...". Once the popup is shown select "Optimize imports" option and then click on "Run".
 

