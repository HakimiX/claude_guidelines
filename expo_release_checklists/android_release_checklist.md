# android_release_checklist.md (Google Play Store) — Expo + EAS

## 0) Accounts & access
- [ ] Google Play Developer account
- [ ] Play Console access with correct permissions
- [ ] A website/domain you control (privacy policy + optional account deletion page)

## 1) App identity (must be stable)
- [ ] `android.package` set and final :contentReference[oaicite:17]{index=17}
- [ ] Versioning:
  - [ ] `expo.version` (marketing version)
  - [ ] `android.versionCode` increments every upload

## 2) Target SDK compliance (critical)
- [ ] Your build targets the required Android API level for new apps/updates
  - As of Aug 31, 2025: target Android 15 (API 35) or higher for new apps and updates :contentReference[oaicite:18]{index=18}
- [ ] Confirm Expo SDK / build tooling outputs target 35+ (and app still works with Android 15 behavior changes)

## 3) EAS build readiness (Android)
- [ ] `eas-cli` installed + logged in
- [ ] `eas.json` has `production` profile producing **AAB** (Android App Bundle)
- [ ] Keystore / signing:
  - [ ] EAS-managed keystore or your own keystore backed up safely
- [ ] Build:
  - [ ] `eas build --platform android --profile production` :contentReference[oaicite:19]{index=19}

## 4) Google Play submission prerequisites (EAS Submit specifics)
- [ ] Google Service Account created + JSON key uploaded to EAS (for automated submits) :contentReference[oaicite:20]{index=20}
- [ ] **First upload must be manual at least once** (Play API limitation) :contentReference[oaicite:21]{index=21}

## 5) Permissions & sensitive access (Play policy + runtime prompts)
### Location (foreground + background)
- [ ] Foreground location permissions only if needed:
  - [ ] `ACCESS_COARSE_LOCATION` and/or `ACCESS_FINE_LOCATION` :contentReference[oaicite:22]{index=22}
- [ ] Background location only if truly necessary:
  - [ ] `ACCESS_BACKGROUND_LOCATION` and follow Play background location guidance :contentReference[oaicite:23]{index=23}
- [ ] If you run location in background via a foreground service:
  - [ ] Foreground service shows a persistent notification (required by Android behavior for foreground services) :contentReference[oaicite:24]{index=24}

### Notifications (Android 13+)
- [ ] If you notify users, handle runtime notification permission where required

### Camera / Microphone / Files (only if used)
- [ ] Only declare what you use
- [ ] Be ready to justify “sensitive permissions/data” in Play Console declarations

## 6) Privacy policy & Data Safety (mandatory and commonly rejected)
- [ ] Privacy policy URL prepared and added where required (store listing + in-app when needed) :contentReference[oaicite:25]{index=25}
- [ ] Data Safety form completed accurately (data collected/shared + security practices) :contentReference[oaicite:26]{index=26}
- [ ] If accounts exist:
  - [ ] Account deletion compliance answered in Data Safety form (and provide required link if in scope) :contentReference[oaicite:27]{index=27}

## 7) Store listing assets & text (Main store listing)
### Required assets (per Play Console Help)
- [ ] App icon (high-res):
  - [ ] 512×512 PNG (32-bit with alpha), <= 1024KB :contentReference[oaicite:28]{index=28}
- [ ] Short description:
  - [ ] <= 80 characters :contentReference[oaicite:29]{index=29}
- [ ] Feature graphic:
  - [ ] 1024×500 JPG or 24-bit PNG (no alpha) :contentReference[oaicite:30]{index=30}
- [ ] Screenshots:
  - [ ] Up to 8 screenshots per device type :contentReference[oaicite:31]{index=31}

### Recommended metadata pack
- [ ] App title (keep it clean, brand-safe)
- [ ] Full description (what it does, key features, what users get)
- [ ] Category + tags
- [ ] Localization (da-DK + en-US, etc.)
- [ ] Promo video (optional) + ensure it meets Play requirements if used :contentReference[oaicite:32]{index=32}

## 8) Play Console “App content” section (frequent blocker)
- [ ] Content rating questionnaire completed
- [ ] Target audience / “Designed for Families” settings (if relevant)
- [ ] Ads declaration (whether you show ads)
- [ ] Permissions declarations (esp. background location)
- [ ] Data Safety completed (see above) :contentReference[oaicite:33]{index=33}

## 9) Testing & pre-launch quality gates
- [ ] Internal testing track build distributed
- [ ] Closed testing (optional) with real devices
- [ ] Review Play Console “Pre-launch report” warnings and fix crashes/ANRs
- [ ] Validate:
  - [ ] Fresh install
  - [ ] Upgrade path
  - [ ] Permissions flow (deny/allow/approx location)
  - [ ] Background behavior (if any) + battery impact

## 10) Release steps
- [ ] Create Production release in Play Console
- [ ] Upload AAB
- [ ] Add release notes
- [ ] Choose rollout strategy (staged rollout recommended)
- [ ] Submit for review / publish

## 11) EAS Submit (optional automation)
- [ ] `eas submit --platform android` (after the first manual upload is done) :contentReference[oaicite:34]{index=34}

---

## Expo config snippet reminders (Android)
- [ ] `android.package`
- [ ] `android.versionCode`
- [ ] Use only necessary permissions; background location requires extra scrutiny :contentReference[oaicite:35]{index=35}
- [ ] Ensure target API level compliance (API 35+) :contentReference[oaicite:36]{index=36}
