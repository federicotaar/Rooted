# Rooted - App Store checklist

Everything needed to ship Rooted on the App Store. Current status: **not submitted** (no paid Apple Developer account yet, $99/year required).

## Account
- [ ] Apple Developer Program membership ($99/year) - required for App Store distribution and push notifications
- [ ] App Store Connect app record: bundle id `com.federicotaar.rooted`, name "Rooted"

## Build and signing
- [ ] Archive with a real distribution certificate (CI currently builds unsigned IPAs for sideloading)
- [ ] App icon 1024x1024 without alpha - done, `Rooted/Assets.xcassets/AppIcon`
- [ ] Version 1.0.0 + build number for the first submission

## Required content
- [ ] Screenshots: 6.9" (iPhone 17 Pro Max, 1320x2868) and 6.5" (1284x2778) - generator: CI `shots/` branch has plain captures; final ones should be re-shot on the largest simulator with marketing frames if wanted
- [ ] Description (draft below), keywords, support URL (can be the GitHub repo), marketing URL (optional)
- [ ] Privacy policy URL - **required**. Rooted uses anonymous accounts on a Cloudflare Worker and stores journals on-device. A simple policy page in this repo (GitHub Pages) is enough.
- [ ] Age rating questionnaire: 4+ (no objectionable content; trivia is Bible text)

## Privacy nutrition labels
- Prayer journal, highlights, bookmarks, reading progress: **stored on device only, not collected**
- Anonymous account id + friend/group posts, prayer-wall posts, meetup RSVPs: collected, not linked to identity (anonymous handle), not used for tracking
- No ads, no analytics SDKs, no third-party tracking -> "Data Not Collected" mostly applies except the social content above

## App Review notes
- Demo flow: onboarding needs no account; friends/groups work in "Demo (offline)" mode without network
- No sign-in required to read the Bible, plans, journal or trivia
- Background content: none (local notifications only)

## Screen time / Focus integration - feasibility verdict
The spec's screen-time guard (block distracting apps until today's reading is done) needs Apple's **FamilyControls + DeviceActivity** frameworks:
- the entitlement must be requested from Apple and approved per app,
- the blocking UI runs in a separate DeviceActivityMonitor extension that must be **signed with a paid team**,
- sideloaded/free-team installs cannot deliver it reliably.
Decision: **deferred until the paid developer account exists**. The code path is designed so it can slot in later (streak/reading state already tracked in DayLog).

## Rejection risks to clear before submission
- [ ] The app name "Rooted" must be free on the App Store (check before submitting; fallback "Rooted - Daily Faith")
- [ ] bible-api.com terms: public-domain translations only (KJV/WEB) - fine
- [ ] Widget extension must be signed with the same team id (automatic with normal archiving)

## Draft description
Rooted is a quiet daily rhythm of scripture and prayer, shared with friends and small groups. Verse of the day, Bible reader with highlights and bookmarks, reading plans, a private prayer journal that never leaves your phone, Bible trivia, accountability partners, meetups and a gentle encouragement wall. No feeds to doomscroll, no ads, no accounts with your personal data.
