# Dayform — user testing

Dayform is a fitness and nutrition tracker for Android and iPhone. It covers food logging (including about 700 Indian dishes), a personal diet plan, workouts, GPS activities, weight, measurements and sleep. Your data is kept to your own account.

**This is a test version.** Things may break, and test data may be reset between builds. Please don't rely on it as your only record.

This repo holds only the test builds, these instructions and the feedback forms. The app's source code is private.

| | |
|---|---|
| Current build | **Build 2** (20 Dec 2026) · app version 0.1.0 (versionCode 2) |
| Android | [Download the APK from Releases](https://github.com/bokadiadarshan49-ai/dayform-testing/releases/latest) |
| iPhone | Through the free **Expo Go** app, by invitation (see below) |
| Report a problem | [Open an issue](https://github.com/bokadiadarshan49-ai/dayform-testing/issues/new/choose) |
| What to test | [TEST_PLAN.md](TEST_PLAN.md) |
| Privacy | [PRIVACY.md](PRIVACY.md) |
| Where every build is published | [TRACKER.md](TRACKER.md) |

## Install on Android

Use **one** of these. They all install the same app, signed with the same key.

1. **GitHub Releases** (no account needed): open [the latest release](https://github.com/bokadiadarshan49-ai/dayform-testing/releases/latest) on your phone and download `dayform-build-2.apk` under *Assets*.
2. **Expo install page** (no account needed): https://expo.dev/accounts/darshan-bokadia/projects/dayform/builds/5409ebed-dfb9-4f6e-ae81-7925c674aeb1
3. **Firebase App Tester** (Google account needed; you get told about every new build): open the [Dayform tester invite](https://appdistribution.firebase.dev/i/e2ff204bbb1156bc) on your Android phone, sign in with Google and accept. Firebase then walks you through installing its *App Tester* app, where you download Dayform. Joining shares your Google email with the Dayform developer only; it isn't shown publicly. You can leave any time from the App Tester app.

Then:

- Open the downloaded file. Android asks you to allow your browser (or Files app) to **install unknown apps**. Allow it for this install only.
- If Google Play Protect shows "unsafe app" or "unknown developer", tap **More details → Install anyway**. This shows for any app not installed from the Play Store.
- If you already have an older Dayform test build, the new one installs over it and keeps your data.

**Only install Dayform from the links above.** Copies on other APK sites are not ours and may be modified. To check your file, its SHA-256 checksum is listed in the release notes.

## Install on iPhone

iPhone testing uses **Expo Go**, a free app from the App Store. Apple charges for TestFlight, so this test doesn't use it.

1. Ask the person who invited you to add you as a tester. **Don't post your email in an issue**: issues are public.
2. Accept the invitation email from Expo and create a free Expo account if you don't have one.
3. Install **Expo Go** from the App Store and sign in with the same Expo account.
4. In Expo Go, open **Projects → dayform → preview**.

On iPhone (Expo Go) Apple Health isn't available, and GPS records only while Dayform is open on screen.

## First steps in the app

1. Tap **Create account**. You'll get a 6-digit code by email to confirm it.
2. Fill in the short setup, then try the things in [TEST_PLAN.md](TEST_PLAN.md).

## Give feedback

Use the [issue forms](https://github.com/bokadiadarshan49-ai/dayform-testing/issues/new/choose) (a free GitHub account is needed):

- **Bug report**: something is broken or wrong.
- **Feedback or idea**: something is confusing, missing or could be better.
- **Food data problem**: a food is missing, or its nutrients or serving size look wrong.

Issues are public. **Don't include your email, phone number, exact location or health details you want to keep private.** Crop or blur screenshots first.

No GitHub account? Send your feedback to the person who invited you.

Found a security or privacy problem? Please report it privately: [Report a vulnerability](https://github.com/bokadiadarshan49-ai/dayform-testing/security/advisories/new). Don't open a public issue.

## Known limits in Build 2

- **Logging from a photo is switched off** for now. The button appears once it's enabled.
- These dishes aren't in the food list by name yet: jalebi, vada pav, pani puri, misal, momos, modak, undhiyu, khandvi, paniyaram, chicken tikka, pav bhaji, aloo tikki, gulab jamun, kachori, bhatura. Add them as a custom food, or report them with the *Food data problem* form.
- The app isn't in the Google Play Store or Apple App Store yet.
- Nothing in Dayform is medical advice. Talk to a doctor before big diet changes, especially if you are pregnant, under 18 or have a health condition.
