# Prolific Study Tracker

A browser extension (Chrome and Firefox) that finds new Prolific studies, alerts you to the good ones, and tracks your studies and earnings. Free, no account, and your data stays in your browser.

> Independent project, not affiliated with, endorsed by or connected to Prolific.

## Features

### Finding studies
- **Pending and Ignored lists** with reward, hourly rate, duration, places left and researcher. Sort any column, ignore or restore with one click, undo, and open studies in a new tab.
- **Check for new studies** in the background, even with no Prolific tab open. Choose the interval (10 seconds to 3 minutes), use **Check now**, or **Re-check old studies** to clean out studies that are gone or full.
- **Full studies** go to Ignored on their own and come back to Pending if they reopen. Studies are never hidden just because they dropped off Prolific's list, because they can still be started from a link.
- **Hourly rate** uses Prolific's average when it is sensible and the intended rate otherwise.

### Alerts
The **Alerts** tab controls sound and desktop notifications:
- **Alert on pay**: only alert for studies at or above a rate you choose.
- **Good pay**: a separate sound for high-paying studies.
- **Quick studies**: rule for short studies.
- **Block alerts**: skip studies by researcher, title start or rate below a value.
- **Study is back**: alert when a full study reopens.
- **Study timer**: warning beeps (see below).
- Pick your sounds, set a volume, and test them.

### On Prolific's own pages
- **Study timer** on a study's page: counts down the reservation time after Reserve, then your time against the maximum allowed time after Start, and beeps as the limit nears. It stops when the study is submitted.
- **Researcher history** on a study page: your own past studies with that researcher (count, average rate, bonuses, rejections), taken from your log only.
- **Prolific Tea links**: the researcher's name links to their Prolific Tea page.
- **Currency tags**: reward and rate tags are shown in your display currency.
- **Today chip** in the page header, a **Retry Start/Reserve** helper (stops after 10 clicks), and optional hiding of the chat button, "Desktop" link and "Refer a friend".
- Optional **dark mode for Prolific** (experimental).

### Dashboard and earnings
- **Dashboard** (full view on Prolific) and the **toolbar popup** share the same tabs: Overview, Pending, Ignored, Completed, Alerts, Settings and About.
- **Overview**: earnings for today, week, month, year and all time, split into approved and awaiting review, plus charts by day and by month.
- **Completed**: base reward, bonuses, adjustments, estimated vs actual rate and submission status.
- **Toolbar badge**: pick today, this week, this month, this year, last 7 or 30 days, or the number of pending studies.
- **Side panel** (Chrome): keeps the tracker open beside any page. Set the toolbar icon to open the popup or the side panel.
- **Light, dark or system theme.**

### Import and export
- **Import submissions** from Prolific by page range. Duplicates are skipped.
- **Export** to CSV, choosing which statuses to include (Approved and Awaiting review by default). **JSON backup** and restore.

### Currency
Display in GBP, USD, EUR or other currencies, or keep the original. Rates are fixed ECB reference rates (no live fetching) and are reviewed about twice a year.

## Install

### From a store
Chrome Web Store and Firefox Add-ons links will be added here once published.

### From source (no build step)
**Chrome / Edge / Brave:** open `chrome://extensions`, turn on Developer mode, click **Load unpacked** and select this folder.

**Firefox (140+):** run `scripts/package.sh`, then open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on** and pick `manifest.json` inside `dist/firefox`. The side panel is Chrome only.

## First use
1. Sign in to Prolific in the same browser.
2. Open the popup, go to **Settings**, and choose your display currency and badge.
3. Open **Alerts** to set your rate and sounds.
4. Optionally run **Import submissions** to load your history.

## Permissions
| Permission | Why |
|---|---|
| `storage`, `unlimitedStorage` | Keep your log and settings on your device |
| `alarms` | Run background checks |
| `notifications` | Desktop alerts |
| `offscreen` | Play alert sounds from the background (Chrome) |
| `scripting` | Work with Prolific pages |
| `sidePanel` | Side panel (Chrome) |
| `app.prolific.com`, `api.prolific.com`, `internal-api.prolific.com` | Read studies and submissions using your own signed-in session |

The extension talks only to Prolific. Your sign-in token is kept in session storage and never leaves the browser.

## Privacy
Everything is stored locally. Nothing is sent to the developer or any third party, and there is no analytics. See the [Privacy Policy](https://github.com/ne-mshop/prolific-study-tracker/blob/main/PRIVACY.md).

## Development
Plain JavaScript, Manifest V3, no build step. Load order is set in `manifest.json` and `popup.html`. See [CLAUDE.md](CLAUDE.md) for conventions.

- **Tests**: `npm run mock` runs Playwright against the unpacked extension with fake studies and a fake Prolific. Other scenarios are listed in [tests/mock/README.md](tests/mock/README.md). Some tests play real sounds.
- **Packaging**: `scripts/package.sh` builds `dist/*-chrome.zip` and `dist/*-firefox.zip`.
- **Docs**: [Prolific notes](docs/PROLIFIC-NOTES.md) (API, fields, selectors), [study lifecycle](docs/STUDY-LIFECYCLE.md), [releasing](docs/RELEASING.md), [roadmap](ROADMAP.md).

## Support
Free to use. If it helps you, you can [buy the developer a coffee on Ko-fi](https://ko-fi.com/nme66420). Report bugs or ideas through [GitHub issues](https://github.com/ne-mshop/prolific-study-tracker/issues) or email ne.mshop@gmail.com.

## Credits
Sounds: "Warm Success Notification" by zenosounds ([Freesound](https://freesound.org/people/zenosounds/sounds/878437/), CC BY 4.0). Charts by Chart.js, dates by Luxon.
