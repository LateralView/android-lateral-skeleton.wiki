## Something about TDD

Test-driven development is an iterative process of writing automated tests that define a feature before development, writing code to pass the tests, and finally refactoring the code to meet project architecture standards. Specifically, proper TDD is essential when you consider a platform such as Android, a fragmented and relatively test-hostile environment.

There are multiple frameworks for test-driven development on Android. Most of these are built on top of the default Android JUnit testing library, and are useful for post-development testing. Android testing is tedious, but important and beneficial considering the vast, fragmented world of Android.

Robolectric is currently being implemented successfully on certain major Android projects on different big companies. The developers and QA can collaborate to successfully integrate these projects with an internal Jenkins CI server and a Pulse Project Monitor, which ensures collaborative quality control and clean builds on every version control push.

## Android TDD Generics

Android testing in general is done using JUnit and InstrumentationTestRunners that are provided by Google by default. These are good for writing Unit Test Cases after application development and prototyping. However, basic Unit Testing and mocking with the Android Dalvik VM has many speed and performance issues. This does not help the fact that Android is the most fragmented and, as a result, a rather hostile environment for test-driven development.

## Starting with Robolectric

_Fundamentals_

This framework provides testable behaviour by intercepting calls to Android classes through “shadow classes” and mocking part of the Android framework (contained in the android.jar file). Robolectric can be combined with build automation tools (Maven), mocking frameworks (Mockito), and dependency injection frameworks (Roboguice) to provide a modular way of testing bulk of the Android SDK functionality (including layouts, services and networking) in a more flexible manner than Google’s default testing framework.

An important feature of Robolectric is that it works without the need for emulation on a device or emulator, which can be slow and cumbersome. Robolectric instead runs your tests directly in the JVM (Java Virtual Machine), and reduces typical test overhead times significantly, thus providing the quick turnaround a developer needs to write tests, write code and then refactor. This also enables the developers to run the Android tests in continuous integration environments without any additional setup.

_Start testing_

1. Add Robolectric dependencies to gradle file.

   ```
   testCompile 'junit:junit:4.12'
   testCompile 'org.mockito:mockito-core:1.10.19'
   testCompile 'org.robolectric:robolectric:3.0-rc2'
   testCompile 'org.robolectric:shadows-support-v4:3.0'
   ```

   (Check on latest versions for better support on new Android SDK) 

2. Add unit test in the build variants tab in android studio. At this point Android Studio will detect the test folder located at src.

_Note for Linux or Mac users_

If you are on Linux or on a Mac, you will probably need to configure the default JUnit test runner configuration in order to work around a bug where Android Studio does not set the working directory to the module being tested. This can be accomplished by editing the run configurations, Defaults -> JUnit and changing the working directory value to $MODULE_DIR$.

_Creating a test_

To start writing tests here’s a reference to the [Writing Your First Test](http://robolectric.org/writing-a-test/) page on Robolectric. Also you can enjoy our full project on [github](https://github.com/LateralView/android-lateralview-tdd) about Android TDD, with more examples!  

To check wich major changes have been applied to new Robolectric version, please visit [Robolectric wiki](https://github.com/robolectric/robolectric/wiki/2.4-to-3.0-Upgrade-Guide).