
## Before starting

* To develop for iOS, you have to use an Apple device (e.g., macbook).
* To make distributable apps (e.g., IPA/`.ipa`), you also need to an Apple Developer license that costs money (about 99 USD a year).
* It is possible to develop apps for iOS for free, as well as run the debugger on a USB-connected device (e.g., iPhone), but to make distributable apps you need to own a license.

## Setup IDE

To build for iOS, you will need to use XCode. It is possible to develop using a different IDE such as VS Code, but to build for iOS you need XCode.

I successfully developed a distributed IPA using macOS-12 with XCode 14.2, so I would recommend the same (see [here](https://developer.apple.com/xcode/resources/) for how to download XCode). I had issues with signing the IPA for older versions of XCode with older OS, i.e., macOS-11 and XCode 13, so I would recommend using the later versions (or preferably the same).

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

## Useful resources

1. If you experience any issues with building the IPA with GitHub Actions, you can check which tools and versions that are bundled as part of a specific OS-version, for instance for `macos-12`, see [here](https://github.com/actions/runner-images/blob/main/images/macos/macos-12-Readme.md).

2. [This resource](https://docs.codemagic.io/troubleshooting/common-ios-issues/) was also very helpful in me understanding why I was unable to sign my IPA with the Actions CI.

3. When building the IPA and to be able to sign it with GitHub Actions CI workflows, [here](https://github.com/flutter/flutter/issues/106612#issuecomment-1179567877) is a good example on how the generated `exportOptions.plist` should look like.

4. If you are getting issues with Provisioning Profiles in the CI, [codemagic](https://docs.flutter.dev/deployment/ios#create-a-build-archive-with-codemagic-cli-tools) made it possible a one-liner. Just be sure to install it using `pip` and calling `xcode-project use-profiles`, which should make the `export_options.plist` for you with automatically filled provision profile (given that you have provided the correct certificate/mobileprovision/passwords to GitHub Secrets).

5. Other useful resources describing how to build IPAs with GitHub Actions from A-B, can be found on [Medium](https://medium.com/team-rockstars-it/the-easiest-way-to-build-a-flutter-ios-app-using-github-actions-plus-a-key-takeaway-for-developers-48cf2ad7c72a), [Apple Docs](https://docs.github.com/en/actions/deployment/deploying-xcode-applications/installing-an-apple-certificate-on-macos-runners-for-xcode-development), [Flutter CI examples](https://github.com/flutter/gallery/tree/main/.github/workflows), and [this blog post](https://damienaicheh.github.io/flutter/github/actions/2021/04/22/build-sign-flutter-ios-github-actions-en.html).

6. To avoid making a commit to test CIs, you can run the Actions locally using [act](https://garrytrinder.github.io/2022/05/run-github-actions-locally-using-act). For instance on macos-11: `brew install act` > `act build` > `act -j build-ipa -P macos-11=-self-hosted`. Note the `-self-hosted`. That is quite important to get it working properly on your local setup. For more info, see [here](https://garrytrinder.github.io/2022/05/run-github-actions-locally-using-act).
