---
name: apple-app
description: Build, sign, notarize and ship a native macOS app end to end — SwiftPM or Xcode bundle, Info.plist, app icon, ad-hoc and Developer ID codesigning, notarization and stapling, DMG/ZIP, GitHub release, Homebrew cask, TCC permissions and entitlements, menu bar (LSUIElement) apps, Sparkle updates, and local-first defaults. Use when creating, packaging, signing, notarizing, distributing or debugging a macOS app.
---

# Apple App

## Initial Response

If the user runs this skill on its own, with no request attached, reply only with:

> I'm ready to help you build and ship a native Mac app.

Otherwise, start on the request.

How to take a macOS app from `swift build` to a signed, notarized, downloadable `.app`.

The through-line: **a Mac app is a folder with a contract.** The bundle layout, the Info.plist keys, the code signature, the notarization ticket and the release artifact are all part of that contract. Get each one right, in order, and the app opens with a double-click on any Mac — no "damaged", no "unidentified developer", no right-click → Open.

## 0. Pick the shape first

| Shape | Use it for | Why |
| --- | --- | --- |
| **SwiftPM executable + `scripts/build-app.sh`** | small tools, menu bar apps, prototypes | no `.xcodeproj` to merge; `swift build -c release` is the whole build |
| **Xcode project** | anything with assets, tests, App Store, many targets | signing, sandbox and asset catalogs come for free |
| **Tauri / Rust + AppKit** | menu bar utilities that must stay tiny | no WebView at idle |

Don't create an Xcode project for a 600-line utility. Don't hand-roll a bundle script for an app with 40 Swift files.

## 1. The bundle is the app

A `.app` is a folder. This is the whole minimum:

```
MyApp.app/
  Contents/
    Info.plist
    MacOS/MyApp            ← the executable
    Resources/AppIcon.icns
```

`Resources/Info.plist` keys that matter:

| Key | Value |
| --- | --- |
| `CFBundleIdentifier` | reverse-DNS, e.g. `com.macforge.myapp` — never change it after release |
| `CFBundleExecutable` | the binary name in `Contents/MacOS` |
| `CFBundleName` / `CFBundleDisplayName` | short name / name in Finder |
| `CFBundlePackageType` | `APPL` |
| `CFBundleShortVersionString` | marketing version, `1.2.0` |
| `CFBundleVersion` | build number, bumped every release |
| `CFBundleIconFile` | `AppIcon` (no extension) |
| `LSMinimumSystemVersion` | `13.0` / `14.0` — the oldest macOS you support |
| `NSHighResolutionCapable` | `true` |
| `LSUIElement` | `true` for menu bar apps with no Dock icon |
| `NSHumanReadableCopyright` | your line |

Then the build script, in this order:

```bash
swift build -c release
BIN="$(swift build -c release --show-bin-path)"
APP="dist/MyApp.app"
mkdir -p "$APP/Contents/MacOS" "$APP/Contents/Resources"
cp "$BIN/MyApp" "$APP/Contents/MacOS/MyApp"
cp Resources/Info.plist "$APP/Contents/Info.plist"
plutil -lint "$APP/Contents/Info.plist"
codesign --force --sign - "$APP"            # ad-hoc: development only
codesign --verify --strict --verbose=2 "$APP"
```

`plutil -lint` and `codesign --verify` must pass before anything else is worth doing. A bundle that fails either is not an app.

Universal binary: `swift build -c release --arch arm64 --arch x86_64`, or `lipo -create` the two slices.

## 2. The icon

One 1024×1024 PNG (or a Swift script that draws it) → an `.iconset` → `iconutil`:

```bash
mkdir MyApp.iconset
for s in 16 32 128 256 512; do
  sips -z $s $s icon-1024.png --out MyApp.iconset/icon_${s}x${s}.png
  sips -z $((s*2)) $((s*2)) icon-1024.png --out MyApp.iconset/icon_${s}x${s}@2x.png
done
iconutil -c icns MyApp.iconset -o MyApp.app/Contents/Resources/AppIcon.icns
```

## 3. The signing ladder

Never skip a rung. Each one is what the next one assumes.

### Rung 1 — ad-hoc (`--sign -`), for development

`codesign --force --sign - MyApp.app`. Runs locally. **Not shippable**: Gatekeeper refuses a downloaded ad-hoc app ("damaged" / "cannot be opened"). Never tell a user to download an ad-hoc build.

### Rung 2 — Developer ID, for distribution

```bash
security find-identity -v -p codesigning            # find your "Developer ID Application: …" identity
codesign --force --options runtime --timestamp \
  --sign "Developer ID Application: Your Name (TEAMID)" \
  --entitlements MyApp.entitlements MyApp.app
```

`--options runtime` = hardened runtime (notarization requires it). `--timestamp` = a trusted timestamp (required). Entitlements only if you actually need them.

### Rung 3 — notarize, then staple

```bash
xcrun notarytool store-credentials "MyApp-notary" \
  --apple-id you@example.com --team-id TEAMID --password "app-specific-password"   # once
ditto -c -k --keepParent MyApp.app MyApp.zip
xcrun notarytool submit MyApp.zip --keychain-profile "MyApp-notary" --wait
xcrun stapler staple MyApp.app
spctl -a -vvv -t install MyApp.app                  # must say "accepted, Notarized Developer ID"
```

Notarize the `.app` before you wrap it in a DMG. If you make a DMG, sign it too, then staple the DMG (`xcrun stapler staple MyApp.dmg`) — the ticket must travel inside the download.

### Rung 4 — ship it

```bash
gh release create v1.2.0 MyApp.zip MyApp.dmg --generate-notes --title "MyApp 1.2.0"
```

- **ZIP** for an app the user drags to `/Applications`.
- **DMG** (`hdiutil create -volname MyApp -srcfolder … -ov -format UDZO MyApp.dmg`) for a window with the app and an `Applications` alias.
- **Homebrew cask** for a one-line install: a `Casks/myapp.rb` in a tap repo, `brew install --cask yourname/tap/myapp`. Add `zap` stanzas so uninstalling is clean.

## 4. Permissions and entitlements (TCC)

Every permission the app touches needs a sentence in Info.plist — without it the app crashes the moment it asks:

| Capability | Info.plist key |
| --- | --- |
| Microphone | `NSMicrophoneUsageDescription` |
| Camera | `NSCameraUsageDescription` |
| Apple Events / automation | `NSAppleEventsUsageDescription` |
| Accessibility control | `NSAccessibilityUsageDescription` |
| Desktop / Documents / Downloads folders | `NSDesktopFolderUsageDescription`, `NSDocumentsFolderUsageDescription`, `NSDownloadsFolderUsageDescription` |
| Removable / network volumes | `NSRemovableVolumesUsageDescription`, `NSNetworkVolumesUsageDescription` |

Some permissions have no plist key — they are checked in code:

- Screen recording: `CGPreflightScreenCaptureAccess()` to test, `CGRequestScreenCaptureAccess()` to ask. The app usually has to be relaunched after the user grants it.
- Accessibility: `AXIsProcessTrustedWithOptions([kAXTrustedCheckOptionPrompt: true] as CFDictionary)`.

Sandbox entitlements (`MyApp.entitlements`):

```xml
<key>com.apple.security.app-sandbox</key><true/>
<key>com.apple.security.device.audio-input</key><true/>
<key>com.apple.security.files.user-selected.read-write</key><true/>
<key>com.apple.security.network.client</key><true/>   <!-- only if it talks to the network -->
```

A sandboxed app's container path (`~/Library/Containers/<bundle-id>`) follows the code signature — changing the signing identity moves the data. Decide sandbox on day one or never.

## 5. Menu bar apps

- `LSUIElement` = `true` in Info.plist (no Dock icon, no app menu), or `NSApp.setActivationPolicy(.accessory)`.
- AppKit: an `NSStatusItem` with a template image (`image.isTemplate = true`) so it adapts to light/dark menu bars.
- SwiftUI: `MenuBarExtra`.
- Keep the process tiny: no WebView at idle. If you need a window, make it a separate, short-lived process.
- Login item: `SMAppService.mainApp.register()` (macOS 13+), with a toggle in settings.

## 6. Updates

- **Sparkle 2**: `SUFeedURL` + `SUPublicEDKey` in Info.plist, `generate_appcast` on a folder of zips, `appcast.xml` hosted on GitHub Pages. Sign updates with an EdDSA key — never ship an updater without a signature check.
- Or, for a one-person app: check `https://api.github.com/repos/OWNER/REPO/releases/latest` on a timer, verify the download, replace, relaunch.

## 7. Local-first defaults

The house style, and the reason people trust a small Mac app:

- No analytics SDK, no account, no network request on launch.
- If the app needs the network, say so in the UI and ask first.
- Data lives in `~/Library/Application Support/<bundle-id>` (or the sandbox container). Logs stay local.
- No telemetry means no telemetry — not even a "crash reporter" that phones home.

## 8. Definition of done

- [ ] `plutil -lint` passes, `codesign --verify --strict` passes.
- [ ] `spctl -a -vvv -t install` says *accepted, Notarized Developer ID*.
- [ ] `xcrun stapler validate MyApp.app` passes.
- [ ] The release artifact downloads, opens with a double-click on a Mac that has never seen the app.
- [ ] Info.plist has a usage string for every permission the app asks for.
- [ ] No network request on launch (check with Little Snitch or `lsof -i`).
- [ ] `CFBundleShortVersionString` equals the release tag; `CFBundleVersion` increased.
- [ ] README says what it does, what macOS it needs, and how to uninstall it.
