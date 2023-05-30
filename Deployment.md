This guide shows how to deploy and update Piwigo NG on both Play Store and Github.

# Requirements

Before we jump to the release process, we need to be sure everything is setup.

## Testing

Login, upload and navigation are critical features, and must work in any cases.

You also need to build the application in release mode, as it can throw errors that cannot be encountered in debug mode :
```
flutter run --release
```

## Version number

Don't forget to increase the app version in the `pubspec.yaml`

```yaml
version: YOUR_VERSION_NAME+YOUR_VERSION_CODE
```

How to choose your version name ?

**major . minor . hotfix**

- major : Stands for major changes to the application, such as the 2.0.0 which redisigned the app's code ans architecture.
- minor : A version that added a noticable feature, such as the search page, tags management, ...
- hotfix : This version includes bug fixing, improvements, and small features.

Once you shoused in hich category your version is, you just need to increment the last version.
If you are adding a major or a minor, remember to set lower categories to 0 :
```yaml
# Old version name
Version: 1.2.8+128

# We add a "minor" update
# New version name
Version: 1.3.0+130
```

Now you have your version name, you need to add the version of code. It's An internal version number. This number is used only to determine whether one version is more recent than another, with higher numbers indicating more recent versions. This is not the version number shown to users.

To define your version code, just concatenate the version name. And so, our version code of 1.3.0 is 130.

Write your version in the `pubspec.yaml` file:
```yaml
version: 1.3.0+130
```

## Pre release (beta)

If you wish to publish this version as a pre-release, or as a part of an open-testing program, simply add `-beta` after the version name like so :
```yaml
version: 1.3.0-beta+130
```

## Git

Don't forget to push the last changes (including the version number) on master, or dedicated branch for pre-releases.
The last commit will be used to tag the version on git.

# Build executables

In order to publish changes for Piwigo NG, you first need to build the executables for each platform.

## Play Store

On the Play Store, we use the AppBundle.
- AppBundle for Play Store
- APK for Github



## Github
- Merge all working branches on **Master**.

*note: **Master** branch must always compile.*

- Build apk
- Create a release tag on **Master**
- Add apk
- Write release notes
- Create release

## Testing
Some functionalities are mandatory and must be tested before release. All tests are manual.

- Login
- Upload
  - Single file
  - Multiple files
  - Large file
- Create / Delete album
- Edit / Move or update / Delete file

## Play store

- Build appBundle
- Access Piwigo NG console
- Add appBundle
- Write release notes
- Roll out release