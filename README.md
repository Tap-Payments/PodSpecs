# Tap Payments CocoaPods specs

CocoaPods trunk became **read-only on 2 December 2026**. Versions already on trunk stay
installable, but trunk accepts no new podspecs. New versions of the Tap iOS SDKs are published here
instead.

## Using it in your app

Add this repo and CocoaPods trunk at the top of your `Podfile`:

```ruby
source 'https://github.com/Tap-Payments/PodSpecs.git'
source 'https://cdn.cocoapods.org/'
```

Both lines are needed: naming any source turns off the default trunk source, and most
dependencies still come from trunk. CocoaPods merges the versions it finds in both, so `pod install`
picks the newest version that your Podfile and the SDKs allow.

Where the `Podfile` lives:

| App | Where to add the two lines |
|---|---|
| iOS (Card-iOS, Checkout-IOS, TapApplePayKit-iOS) | Your app's `Podfile` |
| Flutter using CocoaPods (`card_flutter`, `checkout_flutter`, `tap_apple_pay_flutter`) | `ios/Podfile`. Not needed with Swift Package Manager, which takes the SDKs from their git tags. |
| React Native (`card-react-native`, `checkout-react-native`, `@tap-payments/apple-pay-rn`) | `ios/Podfile` |
| Expo | Add the package to `plugins` in `app.json`. Its config plugin adds the two lines on every `npx expo prebuild`. |

Then run `pod install --repo-update`, or `pod repo update` followed by `pod install`.

Without these lines CocoaPods installs only the versions on trunk:
- Card-iOS 1.0.10
- Checkout-IOS 1.0.7
- TapApplePayKit-iOS 1.0.34

## Pods published here

| Pod | Version | Why it is here |
|---|---|---|
| TapFontKit-iOS | 0.0.13 | Ships the Lato and Tajawal font licences |
| CardlensKit | 0.4.0 | Card-iOS's on-device card scanner, from [aselsherif/react-native-cardlens](https://github.com/aselsherif/react-native-cardlens) at tag `v0.4.0`. Added by hand: the workflow only takes Tap-Payments repositories whose tag equals the version. |

Planned, in release order (each needs the pods above it):

| Pod | Version |
|---|---|
| CommonDataModelsKit-iOS | 1.0.151 |
| TapNetworkKit-iOS | 1.0.19 |
| TapCardScannerWebWrapper-iOS | 0.0.11 |
| TapApplePayKit-iOS | 1.0.35 |
| Card-iOS | 1.0.11 (uses Tap's SwiftEntryKit fork, so it installs beside Checkout-IOS) |
| Checkout-IOS | 1.0.8 |

The folders from 2020 (`goTapAPI`, `TapCountriesKit`, …) are older Tap pods. The current SDKs do not
use them.

## Publishing a version

1. Tag the release in the pod's repository. The tag must equal the podspec's version.
2. In this repository, open **Actions → Publish a podspec → Run workflow** and enter:
   - the repository (ex `Card-iOS`);
   - the tag (ex `1.0.11`);
   - the podspec path, if it is not `<repository>.podspec` at the root (ex
     `TapNetworkKit-iOS/TapNetworkKit-iOS.podspec`).

The workflow does three things:
- It validates the podspec with Xcode 16.4 against this repo and trunk, the same check as
  `pod trunk push`. Xcode 16.4 is used because newer Xcode versions fail validation on
  dependencies that still declare iOS versions below 15.
- It stores the podspec as `<Name>/<version>/<Name>.podspec.json`. JSON is used because some
  podspecs read files from their repository, such as Checkout-IOS reading its version from a Swift
  file, and those files are not here.
- It commits the result to `master`.

Publish a pod's dependencies before the pod itself. Validation of `Card-iOS` 1.0.11, for example,
needs `TapFontKit-iOS` 0.0.13 and `TapCardScannerWebWrapper-iOS` 0.0.11 to be here already.

By hand, from a checkout of the pod's repository at the tag:

```sh
pod spec lint Card-iOS.podspec --allow-warnings \
  --sources=https://github.com/Tap-Payments/PodSpecs.git,https://cdn.cocoapods.org/
mkdir -p ../PodSpecs/Card-iOS/1.0.11
pod ipc spec Card-iOS.podspec > ../PodSpecs/Card-iOS/1.0.11/Card-iOS.podspec.json
```

Then commit and push the new file here.
