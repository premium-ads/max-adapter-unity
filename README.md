# PremiumAds MAX Adapter — Unity

Unity plugin for the PremiumAds mediation adapter on AppLovin MAX (Android + iOS).

## Requirements

- Unity 2022.3 LTS or newer (Unity 6 supported)
- [AppLovin MAX Unity Plugin](https://developers.applovin.com/en/unity/overview/integration) (required)
- [External Dependency Manager for Unity (EDM4U)](https://github.com/googlesamples/unity-jar-resolver) — already included in the AppLovin MAX Unity Plugin. For iOS, use EDM4U 1.2.187 or newer (or Unity's External Dependency Manager 2.1+), which can add Swift packages

## Installation

1. Download `PremiumAdsMaxAdapter.unitypackage` from [Releases](https://github.com/premium-ads/max-adapter-unity/releases)
2. In Unity: **Assets → Import Package → Custom Package** → select the `.unitypackage`
3. Click **Import**
4. EDM4U will automatically resolve native dependencies on next build:
   - **Android:** `net.premiumads.sdk:max-adapter` (from JFrog)
   - **iOS:** `PremiumAdsMaxAdapter` as a Swift package from [max-adapter-ios-spm](https://github.com/premium-ads/max-adapter-ios-spm)

### iOS: Swift Package Manager

The iOS adapter is distributed as a Swift package. Releases after 1.0.1 are not on CocoaPods, because CocoaPods Trunk became read-only on 2 December 2026.

- Keep **Swift Package Manager Integration** turned on in **Assets → External Dependency Manager → iOS Resolver → Settings** (it is on by default). The resolver then adds the package to the generated Xcode project and skips the `PremiumAdsMaxAdapter` pod.
- With an older EDM4U, or with that setting off, the resolver falls back to the pod and installs adapter **1.0.1**. That version works for MAX-only apps but cannot be linked together with the PremiumAds Google (AdMob) adapter — update EDM4U to get 1.0.2.
- The package does not pull in the Google Mobile Ads SDK. It is already in your project if you use AppLovin's Google adapter or the Google Mobile Ads Unity plugin; otherwise add it.

## Configure the MAX Custom Network

In the [AppLovin MAX dashboard](https://dash.applovin.com), add a Custom Network SDK:

| Field | Value |
|-------|-------|
| **Network Name** | `PremiumAds Custom Adapter` |
| **iOS Class Name** | `PremiumAdsMaxAdapter` |
| **Android Class Name** | `net.premiumads.sdk.adapter.max.PremiumAdsAdapter` |
| **Placement / Parameter** | Your PremiumAds ad unit ID |

> **iOS class name.** Use `PremiumAdsMaxAdapter` (adapter 1.0.2 or later). Ad units already set up with the old name `PremiumAdsAdapter` keep working, unless the app also includes the PremiumAds Google (AdMob) adapter: that adapter owns the name `PremiumAdsAdapter`, so in that case the MAX custom network must use `PremiumAdsMaxAdapter`.

Supported formats: Banner, MREC, Interstitial, Rewarded, Native. App Open is not supported.

## Usage

The adapter works automatically through the AppLovin MAX Unity Plugin — no extra C# code needed. Load ads as usual through the MAX SDK APIs.

### Optional: Enable debug logging

```csharp
using PremiumAds;

PremiumAdsMaxAdapter.SetDebug(true);
```

Filter logs:
- **Android Logcat:** `tag:PremiumAdsAdapter`
- **iOS Xcode console:** `[PremiumAdsAdapter]`

## Documentation

- [Integration Guide](https://docs.premiumads.net/v2.0/docs/applovin-max)
- [Test Ad Units](https://docs.premiumads.net/v2.0/docs/enabling-test-ads)

## Building from source

With Unity installed:

```bash
./build-unitypackage.sh [unity-version]
# Example:
./build-unitypackage.sh 6000.4.1f1
```

Without Unity installed, the package can also be built directly from the committed `.meta` files:

```bash
./scripts/pack-unitypackage.sh
```

Either way, the output `.unitypackage` will be in `dist/`.

## Support

Questions or integration issues: contact@premiumads.net
