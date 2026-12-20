# Privacy note for testers

Last updated: 20 December 2026 (Build 2)

Dayform is in testing. This note explains what happens to the data you enter during the test. The same information is in the app under **Settings → Privacy**.

## What we store, and where

- **Your account:** email address and password (stored only as a secure hash), used to sign in.
- **What you log:** foods, water, diet-plan details (such as height, weight, birth date and activity level), workouts, GPS routes of activities you record, weight, measurements and sleep.
- **On your phone:** a database just for your account. If someone else signs in on the same phone, they get a separate database and can't see yours. Your sign-in token is kept in the phone's secure storage.
- **On the Dayform server:** a copy of your records so you can restore them on a new phone. The server runs on Vercel and the database on Supabase, both in the Mumbai (India) region. Every record is tied to your account, and the database refuses access to other accounts.

## What we don't do

- No advertising and no analytics tools.
- No social feed, no public profile and no sharing of your data.
- Server logs record request paths and errors only, never health values, foods, routes or locations.
- We don't sell or share your data.

## Data sent to other services

- **Email:** your email address is used to send the 6-digit sign-up code and password-reset links.
- **Barcode scanning:** only the barcode number is sent to Open Food Facts. **Online food search:** only the words you type.
- **Logging from a photo** (switched off during this test; only when you choose it): that one photo, without location data, goes through the Dayform server to Anthropic's Claude AI to recognise the foods. Dayform doesn't store the photo or the answer.
- **Health Connect / Apple Health** (only if you connect them): read-only, and only the categories you choose.

## Permissions

Each permission is asked for only when you use that feature: location when you start a recording, camera when you scan a barcode or photograph a meal, notifications when you turn on a reminder, and health data when you connect a device. Saying no never blocks manual logging.

## Your control

- **Export:** Settings → Export gives you a copy of your data.
- **Delete:** Settings → Delete account removes your account and your data from the server.
- Test data may be reset between builds; we'll say so in the release notes if it is.

## Feedback is public

Issues in this repo are public. Don't post your email, phone number, exact location or health details there. To report a privacy or security problem privately, use [Report a vulnerability](https://github.com/bokadiadarshan49-ai/dayform-testing/security/advisories/new).

## Not medical advice

Dayform's calorie and protein targets and meal ideas are general guidance, not medical advice. Talk to a doctor before big diet changes, especially if you are under 18, pregnant or breastfeeding, or have a health condition.
