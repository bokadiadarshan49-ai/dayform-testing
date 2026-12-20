# Distribution tracker

Where every Dayform test build is published, who can get it, and its status. This file is updated with each build.

Last updated: 20 Dec 2026

## Builds

| Build | Date | Version | Android | iPhone (Expo Go) | What changed |
|---|---|---|---|---|---|
| **2** (current) | 20 Dec 2026 | 0.1.0, versionCode 2 | EAS build `5409ebed`, APK SHA-256 `24fb0918b06af720e35c9515a1a288b23e78ac1a9c4c0ba713b548fed0649acb` | EAS Update group `22d36f70`, runtime `exposdk:58.0.0` | About 700 Indian dishes, diet plan, photo logging (switched off), search fixes. See [CHANGELOG.md](CHANGELOG.md). |
| 1 | 14 Dec 2026 | 0.1.0, versionCode 1 | EAS build `a4832a85` | First Expo Go update | First test build |

Every Android build is signed with the same key, held by Expo. Signing certificate SHA-256: `1b48c9fcecd7a3c18562cfd1c3c2096ba8632a45c89f3974f3bc043ebaf69fb5`. Android 8.0 or newer.

## Platforms

| Platform | What testers get | Link | Who can get it | Build 2 status |
|---|---|---|---|---|
| GitHub Releases | Android APK download | [Releases](https://github.com/bokadiadarshan49-ai/dayform-testing/releases) | Anyone with the link, no account | ✅ Live since 20 Dec |
| Expo install page | Android APK download | [Build 2 page](https://expo.dev/accounts/darshan-bokadia/projects/dayform/builds/5409ebed-dfb9-4f6e-ae81-7925c674aeb1) | Anyone with the link, no account | ✅ Live since 20 Dec |
| Expo Go (EAS Update, branch `preview`) | iPhone app inside Expo Go | Expo Go → Projects → dayform → preview | Invited members of the Expo organization only | ✅ Live since 20 Dec |
| Firebase App Distribution | Android APK through the App Tester app, with update emails | [Tester invite](https://appdistribution.firebase.dev/i/e2ff204bbb1156bc) | Anyone with a Google account (open invite link, since 21 Dec) | ✅ Live since 20 Dec (release 0.1.0 (2)) |

## Not used, and why

| Platform | Reason |
|---|---|
| Google Play testing tracks | $25 developer fee |
| Apple TestFlight / App Store | $99 per year Apple Developer Program |
| Diawi | Free tier is limited to about 50 MB; the APK is 135 MB |
| APK mirror sites (APKPure, Uptodown and similar) | Copies we can't update or take down, and a risk of modified files. Not used for safety. |
| Appetize | Free tier allows 3-minute sessions, too short to test |
| BetaList | Every submission is paid, and it needs a website on its own domain |
| Amazon Appstore | Closed to Android phone apps since August 2025 |
| Huawei AppGallery | Needs ID and bank-card copies, and Huawei phones lack the Google services Dayform uses |
| F-Droid | Lists open-source apps only |
| DeployGate, TestApp.io and similar | Free tiers do what Firebase App Distribution already does here |
| Samsung Galaxy Store, Indus Appstore | Free, but they're full store listings with review; kept for a later, steadier build |

## Feedback tracking

- All feedback is in [Issues](https://github.com/bokadiadarshan49-ai/dayform-testing/issues), filed through three forms: bug report, feedback or idea, food data problem.
- New issues get the `needs-triage` label. After review they get a platform label (`android`, `iphone`) and one of `confirmed`, `fixed-next-build`, `wontfix`, `duplicate`.
- The [user testing board](https://github.com/users/bokadiadarshan49-ai/projects/1) shows every issue by status: New → Confirmed → In progress → Fixed in next build → Done.
- When a fix ships, the issue is closed with the build number in a comment.

## Testers

Tester names and emails are **not** kept in this public repo. The live lists are:

- Android (invited): Firebase console → project *Dayform testing* → App Distribution → Testers & Groups (group *Dayform testers*)
- iPhone: Expo → organization `darshan-bokadia` → Members
- Anyone can download the Android APK from Releases or the Expo page without signing up, so those installs aren't counted.
