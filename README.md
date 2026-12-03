<p align="center">
  <img src="assets/banner.png" alt="Rooted - Grow in faith, together." width="100%">
</p>

# Rooted

Grow in faith, together. Rooted is an iPhone app for Christians who want a quiet, daily rhythm of scripture and prayer, shared with friends and small groups. No feeds to doomscroll, no shaming, no leaderboards.

## Features

- **Today**: verse of the day with a short reflection, your streak, daily "I read / I prayed" checkmarks, and a friends feed with Amen, Praying and Proud of you reactions.
- **Bible**: full Bible reader (public-domain KJV and WEB translations) with reading plans.
- **Prayer journal**: private prayers, tracked as open or answered. Journal text never leaves your account's private space.
- **Together**: add friends by invite code, create or join small groups, share verses, and post a "Today card" (what you read, a short note, a tag) with visibility controls: all friends, one group, or only you.
- **Groups**: member list, group Today cards, and a prayer wall where the group can say "I prayed".
- **Bible trivia**: 5 fresh questions a day from a 40+ question bank, shareable with friends.
- **Accountability partners, meetups, encouragement wall**: walk with one friend, plan a meetup, leave a kind word on the group wall.
- **Widgets**: verse of the day + streak on the Home Screen and Lock Screen (inline, circular and rectangular).
- **Prayer timer with Live Activity**: a quiet timer on your Lock Screen and Dynamic Island while you pray.
- **Verse notes**: long-press any verse to write a private note; tap still highlights.
- **Reminders**: local notifications for verse of the day, prayer time and streak-saver, set from Profile.
- **Siri / App Intents**: "Verse of the day", "Log prayer" and "Log reading" shortcuts.
- **Profile**: streaks and stats, translation picker (KJV / WEB), light or dark mode, reminder times, Live or Demo backend switch, and full data deletion.
- **Works offline**: a built-in demo backend lets you try everything without an account.

## Screenshots

<table>
  <tr>
    <td><img src="assets/screenshots/today.png" width="340" alt="Today tab"><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
    <td><img src="assets/screenshots/bible.png" width="340" alt="Bible reader"><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
    <td><img src="assets/screenshots/chapter.png" width="340" alt="Chapter reading"><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
    <td><img src="assets/screenshots/together.png" width="340" alt="Together tab"><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
    <td><img src="assets/screenshots/group.png" width="340" alt="Group page"><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
    <td><img src="assets/screenshots/prayer.png" width="340" alt="Prayer journal"><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
</table>

## Status

Actively developed. What works today:

- [x] App structure, design system, onboarding
- [x] Bible reader with reading plans
- [x] Prayer journal
- [x] Friends, groups, prayer wall, Today cards
- [x] Bible trivia, accountability partners, meetups, encouragement wall
- [x] Live backend (accounts, friend codes, groups, feed, prayer wall)
- [x] Verse-of-the-day + streak widgets (Home Screen and Lock Screen)
- [x] Prayer timer Live Activity (Lock Screen + Dynamic Island)
- [x] Verse notes, highlights and book search
- [x] Local reminders (verse, prayer, streak-saver) and App Intents
- [x] Unit tests run on CI (non-blocking for now)
- [x] Backend token stored in the Keychain
- [x] CI: every push builds an unsigned IPA and takes simulator screenshots

Still to come: see the roadmap below. The app is built and tested in the iOS Simulator on CI; it has not yet been run on a physical iPhone.

## Tech stack

- **App**: SwiftUI, SwiftData, iOS 17+, project generated with XcodeGen
- **Backend**: Cloudflare Workers + D1 (SQLite), anonymous accounts with invite codes (`backend/worker.js`, `backend/schema.sql`)
- **CI**: GitHub Actions on `macos-latest` builds the unsigned IPA, installs it in the iOS Simulator, captures screenshots, and publishes a GitHub Release when a commit message contains `[release]`

## Install

The latest signed-out build is on the [Releases](../../releases) page. Download the `.ipa` and sideload it with [AltStore](https://altstore.io) or [Sideloadly](https://sideloadly.io). The IPA is unsigned, so a free Apple ID is enough to install it.

## Build from source

Repository layout: the Swift sources live in numbered zip snapshots (`1-s02.zip`, `2-s03.zip`, ...). CI and local builds unpack them in sorted order; later zips override earlier files.

```bash
# unpack the sources
for z in ./[0-9]*-s*.zip; do unzip -o "$z"; done

# generate the Xcode project and build
brew install xcodegen
xcodegen generate
open Rooted.xcodeproj
```

Backend (optional, only if you want your own):

```bash
cd backend
npx wrangler d1 create rooted
npx wrangler d1 execute rooted --file=schema.sql
npx wrangler deploy worker.js
```

Then point `LiveBackend` in `Rooted/Backend.swift` at your Worker URL.

## Cost

Rooted runs at **zero cost**:

- **Backend**: Cloudflare Workers and D1 free tiers are more than enough for a friends-and-family user base.
- **CI**: GitHub Actions is free for public repositories.
- **Distribution**: sideloading needs no paid Apple Developer account. Publishing on the App Store would be the only paid step ($99/year).

## Contributing

Issues and pull requests are welcome. If you build on top of this project, keep the same spirit: quiet design, no engagement tricks, privacy first. By opening a pull request you agree that your contribution can be used in the app.

## Roadmap

- [ ] Screen time / Focus mode integration (needs a special Apple entitlement - see APPSTORE.md)
- [ ] Email / Sign in with Apple (accounts are anonymous today)
- [ ] App Store release ($99/year developer account)

## License

No license file yet; all rights reserved.
