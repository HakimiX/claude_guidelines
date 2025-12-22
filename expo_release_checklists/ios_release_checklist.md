# ios_release_checklist.md (Apple App Store / TestFlight) — Expo + EAS

## 0) Accounts & access
- [ ] Apple Developer Program membership (team/individual)
- [ ] App Store Connect access with correct role (Admin/App Manager)
- [ ] A “Company/Developer” support email + domain you control (for Support/Privacy URLs)

## 1) App identity (must be stable forever)
- [ ] `ios.bundleIdentifier` is set and final (changing later is painful) :contentReference[oaicite:0]{index=0}
- [ ] App name (store display name) decided + trademark check
- [ ] App category + secondary category chosen
- [ ] App versioning strategy:
  - [ ] `expo.version` (marketing version)
  - [ ] `ios.buildNumber` increments every upload (required)
- [ ] If you use sign-in providers:
  - [ ] If you offer Google/Facebook/etc login, verify “Sign in with Apple” requirement applicability

## 2) EAS build readiness (iOS)
- [ ] `eas-cli` installed + logged in
- [ ] `eas.json` has a `production` profile
- [ ] Apple signing credentials handled (EAS-managed or your own):
  - [ ] Distribution certificate
  - [ ] Provisioning profile
- [ ] Build with EAS:
  - [ ] `eas build --platform ios --profile production` :contentReference[oaicite:1]{index=1}
- [ ] Apple SDK minimum requirement met (App Store Connect upload must be built with Xcode 16+ / iOS 18 SDK or later) :contentReference[oaicite:2]{index=2}

## 3) Required permission purpose strings (Info.plist via Expo config/plugins)
Apple will reject if you request sensitive permissions without clear purpose strings.

### Location (you already started this)
- [ ] `NSLocationWhenInUseUsageDescription` text is accurate :contentReference[oaicite:3]{index=3}
- [ ] If you request “Always” / background:
  - [ ] `NSLocationAlwaysAndWhenInUseUsageDescription` is set and accurate :contentReference[oaicite:4]{index=4}
  - [ ] `UIBackgroundModes` includes `location` (only if you truly need it) :contentReference[oaicite:5]{index=5}
  - [ ] You have a real user-facing feature that *requires* background location (App Review often checks this closely) :contentReference[oaicite:6]{index=6}

**Suggested copy (edit to match real behavior):**
- When in use: “ParkOp uses your location to show nearby parking garages and improve garage detection while the app is open.”
- Always: “ParkOp uses background location to detect when you enter/exit parking garages and to remember where you parked, even if the app is closed.”

### Camera / Microphone / Photos (only if used)
- [ ] Camera: `NSCameraUsageDescription`
  - Example: “ParkOp uses the camera to scan QR codes or capture parking-related photos.”
- [ ] Microphone: `NSMicrophoneUsageDescription`
  - Example: “ParkOp uses the microphone for voice notes about your parking spot.”
- [ ] Photos: `NSPhotoLibraryUsageDescription` / `NSPhotoLibraryAddUsageDescription`
  - Example: “ParkOp lets you attach a photo of your parking location.”

### Notifications
- [ ] If you use push notifications, confirm your messaging clearly in the permission “pre-prompt” UI

### Tracking (ATT) (only if you track across apps/sites)
- [ ] If you use IDFA or track users, implement ATT prompt + declare correctly

## 4) Background behavior review-proofing (especially for background location)
- [ ] In-app UI explains *why* background location is needed (not only in the permission string)
- [ ] Provide reviewer notes + steps to reproduce the background feature
- [ ] If you can, offer a “While using the app” mode for users who don’t want background
- [ ] Confirm you’re not collecting background location “just in case”

## 5) Privacy & compliance (Apple-side)
- [ ] App Privacy Details (“nutrition label”) completed truthfully in App Store Connect :contentReference[oaicite:7]{index=7}
- [ ] Privacy policy URL prepared (hosted, public, matches actual data handling)
- [ ] If your app supports account creation:
  - [ ] In-app account deletion flow exists and is easy to find :contentReference[oaicite:8]{index=8}
- [ ] Export compliance (encryption) answered:
  - [ ] Determine if you use only Apple-provided encryption or additional encryption requiring docs :contentReference[oaicite:9]{index=9}

## 6) Apple “Privacy Manifest” (iOS 17+/submission checks)
- [ ] Add/verify `PrivacyInfo.xcprivacy` requirements for “required reason APIs” (including 3rd-party SDKs)
- [ ] If using Expo + libraries, follow Expo guidance to aggregate required reasons correctly :contentReference[oaicite:10]{index=10}

## 7) Store listing assets & metadata (App Store Product Page)
- [ ] App name, subtitle, description, and localization prepared
- [ ] Promotional text (up to 170 chars; editable without new binary) :contentReference[oaicite:11]{index=11}
- [ ] Keywords field filled (up to 100 bytes) :contentReference[oaicite:12]{index=12}
- [ ] Support URL + Marketing URL (optional) ready
- [ ] Screenshots and (optional) app previews meet Apple specs :contentReference[oaicite:13]{index=13}
- [ ] App icon is final and matches brand

**Recommended “asset pack” to prepare**
- [ ] iPhone screenshots (most important device size you support)
- [ ] Optional iPad screenshots (if you support iPad)
- [ ] Optional preview video (App Preview) :contentReference[oaicite:14]{index=14}

## 8) TestFlight workflow (recommended before App Review)
- [ ] Upload build to App Store Connect (via EAS submit or Xcode)
- [ ] Internal testing group created
- [ ] External testing configured (if needed)
- [ ] Test “clean install” scenarios and permission prompts

## 9) Submission checklist (App Store Connect)
- [ ] App Review Information filled:
  - [ ] Contact info
  - [ ] Demo account (if login required)
  - [ ] Review notes describing background location behavior (if applicable)
- [ ] Age rating questionnaire completed
- [ ] Build selected + version created + release notes added
- [ ] Submit for review

## 10) EAS Submit (optional automation)
- [ ] `eas submit --platform ios` (walks you through submission) :contentReference[oaicite:15]{index=15}

---

## Expo config snippet reminders (iOS)
- [ ] `ios.bundleIdentifier`
- [ ] `ios.buildNumber`
- [ ] Plugins add the right purpose strings (like your `expo-location` config)
- [ ] If background location is enabled, ensure `UIBackgroundModes: ["location"]` exists (Expo prebuild handles it in many cases) :contentReference[oaicite:16]{index=16}
