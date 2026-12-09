# ConsumerVPN for macOS

![Swift](https://img.shields.io/badge/swift-5.0-orange)
![Platform macOS](https://img.shields.io/badge/platform-macOS-lightgrey)
![Supports macOS](https://img.shields.io/badge/macOS-universal--binary-blue)
![Supports ARM](https://img.shields.io/badge/ARM-arm64-informational)
![Supports Intel](https://img.shields.io/badge/Intel-x86_64-informational)
![XCFramework Included](https://img.shields.io/badge/XCFramework-included-success)
[![VPNKit 7.3.1](https://img.shields.io/badge/VPNKit-7.3.1-brightgreen)](https://github.com/wlvpn/ConsumerVPN-macOS/blob/main/SDK/Documentation/README.md)

## Overview
ConsumerVPN is a ready-to-brand application built with Swift and the WLVPN VPN SDK. It provides a foundation for your own VPN app and serves as a complete guide for integrating the WLVPN VPN SDK.(VPNkit).     

📚 [Setup Instructions](https://github.com/wlvpn/ConsumerVPN-macOS/tree/main/ConsumerVPN/README.md)

## VPNKit Version
| SDK | Current public version |
|---|---|
| VPNKit (WLVPN Apple SDK) | **7.3.1** |

See the [VPNKit Changelog](https://github.com/wlvpn/ConsumerVPN-macOS/blob/main/SDK/Documentation/Changelog.md#vpnkit-731) for what changed in this release.

> **Maintainer note:** Update this version, the badge above and `SDK/Documentation/README.md` whenever a new public VPNKit release is added to the `SDK` folder.

## 🎨 Theming & Customization
ConsumerVPN includes a built-in theming system to help you quickly rebrand the app:
- Customize colors, typography, and layout in `Theme.swift`
- Replace image and icon assets in `Theme/Assets.xcassets`
- Modify launch screen via `LaunchScreen.storyboard`
- Update legal and onboarding screens using `tos.html` and localized strings

📘 [Theming Guide](https://github.com/wlvpn/ConsumerVPN-macOS-Theme/blob/theme/Primary/Theme%20Guide.md)

## SDK Documentation
For a detailed walkthrough of WLVPN SDK features and integration steps, refer to:

📚 [VPNKit macOS Guide](https://github.com/wlvpn/ConsumerVPN-macOS/blob/main/SDK/Documentation/VPNKit%20macOS%20Guide.md)
