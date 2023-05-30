# Installation

Before you start developing on Piwigo NG, you first need to install it's dependencies.
To do so, you need to install Flutter, [see Flutter installation guide](https://docs.flutter.dev/get-started/install).
*note: we do our best to keep this project up to date.*

Then, clone the project from this repository :
```
git clone git@github.com:Piwigo/piwigo-flutter-app.git
```
Or your repository if you forked it :
```
git clone git@github.com:ACCOUNT_NAME/piwigo-flutter-app.git
```

Finally, go to the project's root and use :
```
flutter pub get
```
To install all dependencies, then :
```
flutter run
```
To launch the application in debug mode.

# File organisation

Here are the files and folders of the app :
- **/android** is the Android configuration folder.
  - **/app/build.gradle** is where you set the supported android versions.
  - **/app/src/main/AndroidManifest.xml** is one important files from **android** folder because it's where you can manage app permissions.
- **/assets** contains app logos and images that will be displayed in-app.
- **/build** is a generated folder that will containts the executables.
- **/l10n** contains all localizations in **.arb** files. You only need to add or remove strings on the **app_en.arb**. Translation is made on [Crowdin](https://crowdin.com/project/piwigo-ng).
- **/lib** contains all the code of the app (like a **src** folder)
- **/crowdin.yaml** helps Crowdin to locate the localization files.
- **/l10n.yaml** is localization configuration file.
- **/pubspec.yaml** is the Flutter and Dart configuration file. You can manage Dart and Piwigo NG version, dependencies, and assets.

Concerning the application's file code architecture from the **lib** folder :
- **/api** is where requests to the Piwigo's API are made.
- **/components** contains all components widgets. You will find basic components like buttons and textfields, but also ones that are so important they needed to be defined in their own file.
- **/models** contains all model class retrieved from the API (like Album, Image, Tag, ...).
- **/services** contains all functionnal classes.
- **/utils** contains constants and useful functions.
- **/views** contains all pages of the application.
- **/app.dart** is the root of the application.

# Create your first page