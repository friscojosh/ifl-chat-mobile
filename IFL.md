# IFL Chat mobile

IFL Chat for iPhone and Android: a fork of the Mattermost mobile app (`ifl/main`, upstream base in `ifl/UPSTREAM`) that connects only to `https://chat.iflgm.com`, signs in with "Sign in with iflgm.com", shows each GM's team chip and gets pushes through IFL's own push proxy. Server: `friscojosh/ifl-chat`. Design and plan: ifl-website `docs/superpowers/specs/2026-11-21-ifl-chat-apps-design.md`, `docs/superpowers/plans/2026-11-21-ifl-chat-apps.md`.

New IFL code: `app/utils/ifl/`, `app/components/ifl/` (inside existing path aliases), `ifl/` (assets, fastlane settings, scripts) and `.github/workflows/ifl-*.yml`. Upstream edits are hooks marked `// IFL:` (`{/* IFL: */}` in JSX), listed below. Nothing generated at build time is committed: CI copies `ifl/assets` to `assets/override` (git-ignored upstream) and `ifl/fastlane.env` to `fastlane/.env.ifl`, and fastlane rewrites identifiers with `COMMIT_CHANGES_TO_GIT=false`.

## Hooks into upstream files

| Location | Purpose |
| --- | --- |
| `app/utils/deep_link/index.ts:30,52` | Refuse a deep link to any server but chat.iflgm.com (`iflAllowsServer`) |
| `app/screens/home/channel_list/channel_list.tsx:28,87` | No server switcher or "Add a server" (`IFL_LOCK_SERVER`) |
| `app/screens/select_team/header.tsx:13,54` | The same on the select-team screen |
| `app/screens/data_erased/index.tsx:17,159-166` | No server switcher on the data-erased screen |
| `app/screens/server/index.tsx:30,97` | The server address field is read-only (if auto-connect fails, nobody can type another server) |
| `app/screens/server/index.tsx:17,447` | The locked app shows `LockedConnect` (logo, "Connecting…", the error and Try again) instead of the server form |
| `app/constants/about_links.ts:5-7` | Terms, privacy and feedback links go to iflgm.com |
| `app/components/post_list/post/header/header.tsx:12,147` | Team chip after the author's name (not on system or webhook posts) |
| `app/components/user_item/user_item.tsx:10,194` | Team chip after the name in user lists (not for bots) |
| `app/components/post_list/post/body/body.tsx:10,16,232,248` | Score and news cards (`IflPostCard`) in place of the message and attachment for `custom_ifl_score` / `custom_ifl_news` posts |
| `app/actions/websocket/event.ts:17,393` | `custom_ifl_team_badges_changed` refetches the chips (`handleIflEvents`) |
| `app/utils/deep_link/index.test.ts:29` | Test-only: upstream's deep-link tests run with any server allowed |
| `app/screens/data_erased/index.test.tsx:19` | Test-only: upstream's data-erased tests run unlocked |

## What the fork changes

- **Locked server.** `config.json` auto-connects to chat.iflgm.com; `IflLockServer` hides the server switcher where upstream hides it for MDM and on the data-erased screen, makes the server address read-only, and refuses deep links to any other host (`app/utils/ifl/config.ts`). About links go to iflgm.com.
- **Connecting screen.** At launch the locked app shows its logo and "Connecting…" while it connects, then goes straight to "Sign in with iflgm.com"; on failure, the error and a Try again button (`app/components/ifl/locked_connect.tsx`). Upstream's "Connect to your server" form never shows.
- **Score and news cards.** A game or story a member sends from iflgm.com (`custom_ifl_score` with `props.ifl_score = {v: 1, id}`, `custom_ifl_news` with `props.ifl_news`) is drawn as the site's chat panel draws it, from chat's `GET /api/v4/ifl/cards/score/<id>` and `/cards/news/<id>` (never from the post's props). Score card: LIVE (pulsing) / FINAL / UPCOMING and the week, then away and home with logo, record, players yet to play while live and score (the provisional score while live, as the site; live with nobody left reads FINAL; the winner bold in the theme's button colour); refetched every 60 s while live and the app is in front; a tap opens `<WebsiteURL>/live/<week>?matchup=<id>`. News card: headshot (`<WebsiteURL>/headshots/<mfl_id>.png`), player, position · NFL team, when, headline, text, who rosters him in each conference (logo + abbreviation, "Free agent") and the source; a tap opens the player's page (an owner chip, the team's). Logos from chat's public `team_badges/logos/<badge_abbr>.png?s=64`, else the abbreviation on the team colour. While a card loads, or when chat answers 404 or 502, the post's message and attachment show; once it draws, the attachment is hidden. A long press opens the post's options. Colours come from the member's theme. `app/utils/ifl/cards.ts`, `app/components/ifl/cards/`.
- **Team chips.** After each GM's name in posts and user lists, from `GET /api/v4/ifl/team_badges` (per server, in memory; on first use, app foreground and the `custom_ifl_team_badges_changed` event; a failed fetch keeps what was there): the team abbreviation on its colour (`IflTeamChipStyle: "abbr"`, phones' choice: no NFL logos), or the logo (`"logo"`). Accessible label "<Team name> · <Conference>". `app/utils/ifl/team_badges.ts`, `app/utils/ifl/websocket.ts`, `app/components/ifl/team_chip.tsx`.

## Overrides (no code)

`scripts/generate-assets.js` copies `assets/override/<path>` over `assets/base/<path>` into `dist/assets/` (JSON shallow-merged); a file with no base counterpart is ignored, so every override keeps a base file's path and name.

- `ifl/assets/config.json`: `DefaultServerUrl` `https://chat.iflgm.com` with `AutoSelectServerUrl` (the server screen connects at once), `DefaultServerName` "IFL Chat", auth schemes `iflchatauth://` / `iflchatauthdev://`, website and notice links, review and onboarding off, and three IFL keys read by `app/utils/ifl/config.ts`: `IflLockServer` (no other servers), `IflTeamChips` (team chip after GMs' names) and `IflTeamChipStyle` (`"abbr"`: abbreviation on the team colour; `"logo"`: the team logo).
- `ifl/assets/i18n/en.json`: 18 strings ("Sign in with iflgm.com" on the GitLab button, "IFL Chat" in place of "Mattermost" where members read it, "the league" for "a team", "the commissioner" for "your System Administrator"). `settings.about.copyright` stays Mattermost's.
- `ifl/assets/images/` (the sign-in button image `Icon_Gitlab*.png`, so the button shows the IFL icon and not GitLab's logo; `logo.png`, `icon.png`), `ifl/assets/release/icons/{ios,android}/` and `ifl/assets/release/splash_screen/{ios,android}/`: generated by `ifl/scripts/gen-icons.sh` (ImageMagick 7 and librsvg) from `ifl/assets/src/ifl-chat-icon-1024.png` (the master icon, `friscojosh/ifl-chat` `branding/`) and `ifl/assets/src/notification.svg` (Android status-bar glyph). `src/` has no base counterpart; CI does not copy it. Android splash colours (`values{,-night}/colors.xml`): the icon's slate `#34465F`.
- `ifl/fastlane.env`: identifiers and schemes for fastlane (no secrets), copied to `fastlane/.env.ifl` and used as `--env ifl`.

## Build and release

`ifl-ci.yml` runs types, lint and the IFL tests on every push and pull request, and builds a debug-signed Android release APK with the placeholder `ifl/ci/google-services.json`. Upstream test and build workflows are disabled.

## Releases

`ifl-release-mobile.yml` runs only when a tag `ifl-mobile-v<version>` (or `ifl-mobile-v<version>-r<n>` for a rebuild of the same version) is pushed; the tag must match `package.json`'s version or the jobs stop before any secret is used. There is no manual trigger. Both jobs run in the `release` environment, which accepts only `ifl-mobile-v*` tags (no approval step since 2026-11-26). The iOS job runs only when the App Store Connect and match secrets are all set (`ios-ready`); otherwise it is skipped with a notice. Release jobs use no caches (`.github/actions/ifl-release-deps` installs gems, npm packages and pods fresh), and before each upload (Play, the GitHub release, TestFlight) they check that the tag still points at the commit that was built. Android: a signed APK attached to the tag's GitHub release (`gh release create <tag> --verify-tag`), then the AAB to Google Play internal testing (`supply`), so a Play failure does not hold back the APK. Gradle retries Maven downloads 6 times with backoff from 2s, since Maven Central sometimes answers runners with 429. iOS: match (read-only) signs, `pilot` uploads to TestFlight. Build numbers are 1000 + the run number on both platforms (Android's is written into `android/app/build.gradle` directly: fastlane's `set_app_build_number` needs Xcode's `agvtool`). To release: `git tag ifl-mobile-v2.46.0 && git push origin ifl-mobile-v2.46.0`, re-run a failed platform's job from the run page. If only the Play upload failed, upload the run's AAB artifact through the Play Developer API instead of rebuilding.

Secrets (environment `release`, set by Josh): `ANDROID_UPLOAD_KEYSTORE` (base64 .jks; one password for store and key, as upstream's gradle reads one), `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_GOOGLE_SERVICES_JSON` (Firebase app `com.iflgm.chat`), `PLAY_SERVICE_ACCOUNT_JSON`, `APPLE_TEAM_ID`, `ASC_API_KEY_P8`, `ASC_API_KEY_ID`, `ASC_API_ISSUER_ID`, `MATCH_PASSWORD`, `MATCH_GIT_DEPLOY_KEY` (write deploy key of `friscojosh/ifl-chat-signing`). `ifl-signing-bootstrap.yml` creates the App Store certificate and the three profiles once: push a release tag first, then `gh workflow run ifl-signing-bootstrap.yml --ref ifl-mobile-v<version>` (it refuses any other ref). Google Play needs the very first AAB uploaded by hand in the Play Console before `supply` can upload. TestFlight builds expire after 90 days: release at least every 60 days.

`ifl-upstream.yml` (weekly, or by hand) never runs upstream code: it fetches only `vX.Y.Z` tags from mattermost/mattermost-mobile, asks git whether the newest unmerged one merges cleanly (`merge --no-commit`, then abort; read-only token, no secrets, no build, no cache), and if so pushes the tag's commit as branch `upstream/<tag>` and opens a pull request into `ifl/main` from a separate job (contents and pull-requests write only), where ordinary `ifl-ci` builds and tests it. A pull request opened by the workflow token does not start CI: close and reopen it. If the upstream commits change `.github/workflows`, the token may not push them and the issue says to merge on a workstation. A third job keeps an "Upstream vX.Y.Z" issue up to date.

## Upstream releases

1. Before merging a release, compare its `app/constants/supported_server.ts` `FULL_VERSION` with the server fork's Mattermost version; if the app needs a newer server, merge the server first.
2. `git fetch upstream --tags`, `git checkout ifl/main`, `git merge <tag>` (or merge the `upstream/<tag>` pull request); keep every `// IFL:` hook, and disable any new upstream workflow (`gh workflow disable`): only `ifl-*.yml` run.
3. `rm -rf assets/override && cp -R ifl/assets assets/override && rm -rf assets/override/src && npm ci && npm run tsc && npx jest app/utils/ifl app/components/ifl`.
4. Set `ifl/UPSTREAM`; push; run the release.

## License

Mattermost mobile is Apache-2.0 (`LICENSE.txt`, `NOTICE.txt`, kept unchanged).
