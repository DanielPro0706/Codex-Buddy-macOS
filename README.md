# Codex Buddy

[简体中文](README.zh-CN.md) | **English**

Codex Buddy for iOS has four tabs: Limits, SnapInsert, CloudSpace, and Settings, with feature configuration consolidated in a dedicated Settings tab. On macOS, the main window sidebar includes Limits, SnapInsert, Connection, and Settings. Limits displays the current usage limit status directly.

| Feature | Platform | Description |
| --- | --- | --- |
| Limits | iOS, macOS | Read Codex usage limits from your Mac, check reset times, and sync the information to your own iPhone, Apple Watch, widgets, and Live Activities. |
| SnapInsert | iOS, macOS | Take photos on your iPhone and transfer them to your Mac clipboard through an end-to-end encrypted relay. With permission, SnapInsert can also send a paste command to the target app. |
| CloudSpace | iOS only | View the connection status, directories, and current workspace of your own gateway in a native interface. Download files on demand for previewing or sharing. If no gateway is configured, the app provides instructions for open-source deployment. |

Codex Buddy is not an official OpenAI product. The macOS source version is `1.2.4` (Build `16`) and supports Simplified Chinese and English. The direct-distribution build is available from [GitHub Releases](https://github.com/DanielPro0706/Codex-Buddy-macOS/releases/latest).

## Unified Pairing

The Connection page in the Mac sidebar displays a unified QR code. Selecting “Pair iPhone” in SnapInsert opens the same page. Scan the code once from either Limits or SnapInsert on your iPhone to save pairing information for both features. Older, single-feature QR codes still pair only their respective features and prompt you to scan the new unified QR code to complete the other connection.

The unified QR code contains the Mac address and access token for Limits, as well as SnapInsert pairing information and the photo encryption key. Scan it only between your own devices. Do not publicly share QR codes, pairing links, or screenshots containing them.

## SnapInsert Accounts and Purchases

The iOS app uses Apple-signed AppTransaction data for authorization. The server associates accounts using the operating environment and a digest of the `appTransactionID`. Each Apple-verified App Store account receives a free allowance of 100 photos per calendar month in Beijing time (UTC+8). An active Buddy Pro monthly subscription removes the photo-count limit for Apple-verified accounts. App Store-distributed iOS builds do not offer invitation-code redemption. Invitation codes remain available only for existing legacy non-App Store flows with rooms that are not bound to an Apple account; neither redemption nor historical invitation grants can unlock unlimited access for Apple-bound rooms. All transfers remain subject to shared relay capacity and queueing constraints. Your App Store purchasing account may differ from your iCloud account.

The monthly subscription is called **Buddy Pro** and is priced at **CNY 1.50/month** in mainland China. For other regions, refer to the App Store. The subscription product identifier is `com.danieldev.CodexBuddyNew.snapinsert.monthly`. The actual price is shown in Apple's purchase interface. App Store Connect product configuration, signature verification, production App Store Server Notifications for subscriptions, and backend deployment must all be configured together. Compiling the source code alone does not create or publish the subscription product. Apple handles payments, and the app supports restoring purchases. To cancel automatic renewal, use Apple's subscription management interface.

Photos are not written to disk on the relay server. However, the server persistently stores account association digests, monthly usage, transfer deduplication identifiers, subscription status, and transaction identifiers. This does not constitute a no-data-logging service. The Mac clipboard and any inserted images are managed by the operating system and the target app, respectively. See the [Privacy Policy](docs/PRIVACY.md) for details.

## CloudSpace (iOS Only)

The [open-source deployment guide](https://github.com/DanielPro0706/codex-icloud-workspace) explains how to set up your own iCloud workspace gateway. CloudSpace uses a native SwiftUI interface and URLSession to access the gateway's existing JSON and WebDAV APIs directly over HTTPS. It displays connection status, directories, and the current workspace, and lets you select a workspace for new conversations. The app does not embed a browser or use browser cookies for authentication.

The server address is stored in local preferences. Optional, separate WebDAV credentials are stored in the current device's Keychain, scoped to the gateway origin. Directory browsing on the existing gateway requires these credentials; read-only status information may use Tailscale identity, depending on the deployment. To access a private network, first connect to your own Tailscale network. This is not an Apple sign-in interface. Do not enter your Apple Account password. The source code does not contain the developer's personal gateway address, keys, or private files.

Files are downloaded to a local temporary directory only when you choose to preview or share them, with a maximum size of 32 MiB per file. Quick Look, sharing recipients, and system temporary directories may retain copies. Clearing the connection does not revoke these copies. The current native interface does not support uploading, modifying, or deleting files.

## Settings and Local Data

The fourth iOS tab is a dedicated Settings page. Limits, SnapInsert, and CloudSpace configuration is consolidated into one form, and privacy information is available on the same page. “Clear Limits Local Data” affects only Limits pairing information, caches, and synchronization keys. SnapInsert pairing must be removed separately. CloudSpace's “Clear Workspace Connection” removes the current address and the separate WebDAV credentials saved for that origin. It does not delete files from iCloud or the gateway, delete copies already shared, or cancel subscriptions.

## Source Code and Building

The complete iOS, macOS, watchOS, and widget source code is maintained in a private repository, which uses `Codex Buddy New.xcodeproj`. This public [macOS repository](https://github.com/DanielPro0706/Codex-Buddy-macOS) contains only the Mac app and required shared modules. Open `Codex Buddy.xcodeproj` to work with this repository. It does not include private iOS targets or personal gateway configurations.

The minimum supported macOS version is macOS 26. The direct-distribution build can use the locally installed, authenticated Codex CLI. The sandboxed Mac App Store build reads logs only from directories explicitly authorized by the user. Release sandboxed builds are updated through the App Store, while direct-distribution builds check GitHub Releases for updates.

Independent distribution requires your own Apple Developer Team, bundle identifiers, CloudKit container, signing configuration, and backend services. Direct distribution requires Developer ID signing, notarization, and Gatekeeper verification. TestFlight builds require App Store Connect configuration. Verification results and release status should be checked separately.
