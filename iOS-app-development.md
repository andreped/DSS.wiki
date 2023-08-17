
## Before starting

* To develop for iOS, you have to use an Apple device (e.g., macbook).
* To make distributable apps (e.g., IPA/`.ipa`), you also need to an Apple Developer license that costs money (about 99 USD a year).
* It is possible to develop apps for iOS for free, as well as run the debugger on a USB-connected device (e.g., iPhone), but to make distributable apps you need to own a license.

## Setup IDE

To build for iOS, you will need to use XCode. It is possible to develop using a different IDE such as VS Code, but to build for iOS you need XCode.

I successfully developed a distributed IPA using macOS-12 with XCode 14.2, so I would recommend the same (see [here](https://developer.apple.com/xcode/resources/) for how to download XCode). I had issues with signing the IPA for older versions of XCode with older OS, i.e., macOS-11 and XCode 13, so I would recommend using the later versions (or preferably the same).

If you experience any issues with building the IPA with GitHub Actions, you can check which tools and versions that are bundled as part of a specific OS-version, for instance for `macos-12`, see [here](https://github.com/actions/runner-images/blob/main/images/macos/macos-12-Readme.md).

[This resource](https://docs.codemagic.io/troubleshooting/common-ios-issues/) was also very helpful in me understanding why I was unable to sign my IPA with the Actions CI.

## Setup Flutter

To use Flutter for iOS development, you will have to have XCode, git, and CocoaPods installed. Information on how to do that can be found on [the Flutter documentations website](https://docs.flutter.dev/get-started/install/macos).

Note that Flutter recommend installing CocoaPods with `gem`, but this resulted in issues on my setup. I used `brew` instead (see [here](https://formulae.brew.sh/formula/cocoapods)):
```
brew install cocoapods
```

## Setting up project

First be sure that Flutter is properly setup by running the command below and resolving all issues:
```
flutter doctor
```

Note that the Android Studio step is not required for iOS.

To use the app with XCode, you will need to initialize the iOS project using `flutter build ios`, and then open the `ios/Runner.xcodeproj` folder in XCode.

## USB debugging

To debug on an iPhone, connect the phone with USB to the macbook, then run the app.

You might need to allow debugging on the phone, but it should work out-of-the-box.