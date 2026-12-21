# Sheepdog for iPhone

A native SwiftUI app (iOS 17 or later) and a status widget for the Home Screen and Lock Screen. View only, like the web page. Alerts still come through Howl, in the Dogear app.

## How it signs in

The app can't use the Cloudflare Access sign-in, so each iPhone gets its own key:

1. The web page (behind Access) makes a key and shows it once as a QR code. Sheepdog stores only its SHA-256.
2. The app keeps the key in the Keychain, on that iPhone only, shared with its widget.
3. It sends the key to `/api/app/v1/*`. That can read status and history, and unlink itself. It can't make or list links, send reports or change anything.

Remove a phone at any time under **iPhone app** on the web page. It stops working at once.

## Setting it up (once)

1. **Cloudflare Access**: add a self-hosted application for `sheepdog.adrianlam.com` with the path `api/app` and a **Bypass** policy. If the policy is limited to some countries, the app only works in those.
2. **App Store Connect**: register the bundle ID `com.adrianlam.sheepdog`, then make an app with it.
3. **Repository secrets** (the same values as Dogear's): `APPLE_TEAM_ID`, `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`. Optional: `HOWL_TOKEN`, a Howl app token, for an alert when a build is ready.
4. Run the **iOS app** workflow on `main`. It sends the build to TestFlight.
5. In App Store Connect, add yourself as an internal tester. Install the app from TestFlight, then link it from the web page.

## Working on it

`xcodegen generate` in this folder makes `Sheepdog.xcodeproj`, which isn't kept in Git. Every pull request that touches `ios/` is built and tested in a simulator, with screenshots of each screen (made-up data) in the run's `ios-screenshots` artifact. Launch a debug build with `-demo good` or `-demo problems` for the same data.

- `Shared/`: the link, the API calls and what the status means, used by the app and the widget.
- `Sheepdog/`: the app. `SheepdogWidget/`: the widget.

The widget refreshes when iOS allows it, about every 15 minutes, so it shows the time of its figures and stops claiming anything after an hour.
