# Privacy Policy: Prolific Study Tracker

_Last updated: 2026-12-15_

Prolific Study Tracker is a browser extension (Chrome and Firefox) that helps you track your own Prolific studies and earnings. It is not affiliated with Prolific.

## What the extension stores
All data is stored locally in your browser's extension storage (`chrome.storage`). It never leaves your device. This includes:
- Study details: title, reward, dates, status, estimated and actual time, and the researcher/publisher name, id and country.
- Your settings and preferences (theme, alerts, sound, currency, timer, and similar).
- Statistics the extension calculates locally from your own study log, such as earnings, hourly rates and per-researcher history.

## Your Prolific sign-in token
To read your studies, the extension reads your Prolific sign-in token from an open Prolific page. It is held in session memory only (`chrome.storage.session`), is cleared when the browser restarts, is never written to disk, and is never included in backups or exports. It is sent only to Prolific, as part of requests to Prolific's own servers.

## Network requests
The extension contacts only Prolific: `app.prolific.com`, `api.prolific.com` and `internal-api.prolific.com`. It uses these to fetch available studies, your submissions and your profile. It does not fetch exchange rates (the rates it uses are fixed and bundled), and it uses no analytics, advertising or tracking. It loads no remote code, and it shares no data with third parties.

## Links you choose to open
- Prolific Tea (`prolifictea.com`): the researcher link opens a search using the study's publisher id. It opens only when you click it.
- Ko-fi (`ko-fi.com`): the optional support link opens only when you click it. The extension sends nothing to Ko-fi.

## Permissions
- `storage`, `unlimitedStorage`: keep your data locally.
- `alarms`: schedule periodic checks for new studies.
- `notifications`: show new-study alerts (local, optional).
- `offscreen`: play alert sounds (local).
- `scripting`: read your sign-in token from an open Prolific tab.
- `sidePanel`: show the extension in the browser side panel.
- Access to `app.prolific.com`, `api.prolific.com` and `internal-api.prolific.com` only.

## Notifications and sound
Alerts and sounds are generated on your device. Nothing is sent to anyone.

## Export and import
You can export your data (CSV or JSON) and import a backup. Files are saved to, and read from, your own device. Nothing is uploaded. Exports never include your sign-in token.

## Page changes on Prolific
Features such as dark mode, hiding page elements and currency conversion change how app.prolific.com looks in your browser. They run locally and send nothing anywhere.

## Retention and deletion
Data is kept until you delete it. You can delete it from the extension's Settings, or by uninstalling the extension. Clearing site data for app.prolific.com does not remove it, because it is stored in the extension rather than the website.

## Children
The extension is intended for people aged 18 or over, as Prolific requires.

## Changes
If this policy changes, the date above will be updated.

## Contact
Open an issue on GitHub (https://github.com/ne-mshop/prolific-study-tracker/issues) or email ne.mshop@gmail.com.
