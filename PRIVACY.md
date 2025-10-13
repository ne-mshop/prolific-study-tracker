# Privacy Policy for Prolific Study Tracker

**Last Updated:** October 11, 2025

## Overview

Prolific Study Tracker is a browser extension that helps you track your Prolific studies, earnings, and completion rates. We are committed to protecting your privacy and being transparent about how your data is handled.

## What Data We Collect

The extension stores the following data **locally in your browser only**:

### Study Information

- Study titles, IDs, and descriptions
- Reward amounts and currency
- Completion times and dates
- Study status (Pending, Completed, Ignored, etc.)
- Researcher names and countries

### User Preferences

- Your Prolific participant ID (for importing past submissions)
- Display currency preference (GBP, USD, EUR)
- Badge display preference (This Month, This Week, etc.)
- Study highlighting and filtering preferences
- Modal window size and position

### Temporary Access Tokens

- When importing past submissions, the extension temporarily accesses your Prolific authentication token from your browser's local storage
- This token is **never stored** by our extension
- It is only used for the duration of the import request to fetch your submission history from Prolific's API

## Where Data Is Stored

**All data is stored locally in your browser's localStorage.**

- No data is sent to external servers (except Prolific's own API when you choose to import)
- No data is shared with third parties
- No analytics or tracking services are used
- No personal data leaves your device

## What We Do NOT Collect

- ❌ No personal identifying information beyond your Prolific ID (which you provide)
- ❌ No browsing history
- ❌ No data from other websites
- ❌ No email addresses or contact information
- ❌ No financial information (credit cards, bank accounts, etc.)
- ❌ No location data
- ❌ No device information

## Data Usage

The data collected is used solely for:

1. **Tracking Studies**: Displaying your study history and status
2. **Calculating Earnings**: Showing daily and monthly earnings in charts
3. **Improving UX**: Remembering your preferences and modal settings
4. **Importing History**: Fetching your past submissions from Prolific (only when you click "Import")

## Data Sharing

**We do not share, sell, or transfer your data to anyone.**

The only external communication is:

- **Prolific's API** (internal-api.prolific.com) - Only when you use the import feature, to fetch your submission history
- **Frankfurter API** (api.frankfurter.app) - Optional, only for live exchange rates if you grant permission

Both of these use standard HTTPS connections and comply with their respective privacy policies.

## Your Data Rights

You have complete control over your data:

### View Your Data

All data is stored in your browser's localStorage under the key `prolific_study_tracker`

### Delete Your Data

- **Option 1**: Uninstall the extension (automatically removes all data)
- **Option 2**: Clear your browser's localStorage for app.prolific.com
- **Option 3**: Use your browser's "Clear browsing data" feature

### Export Your Data

You can manually access your data via browser developer tools:

1. Open Developer Tools (F12)
2. Go to Application/Storage → Local Storage
3. Find `prolific_study_tracker` key

## Data Security

- All data is stored using your browser's built-in localStorage encryption
- The extension runs entirely in your browser with no external server
- No data transmission except to Prolific's API (when you choose to import)
- The extension uses secure HTTPS connections for all API requests

## Incognito/Private Mode

The extension is designed to work safely in incognito/private browsing mode. However, note that:

- Some browsers restrict localStorage in private mode
- Data saved in private mode may not persist after the session ends
- This is a browser security feature, not a limitation of our extension

## Third-Party Services

### Prolific API

When you use the import feature, we fetch data from Prolific's API (internal-api.prolific.com). This is subject to [Prolific's Privacy Policy](https://www.prolific.com/privacy-policy).

### Frankfurter API (Optional)

If you grant permission, we fetch live exchange rates from api.frankfurter.app. This service does not track users and is GDPR compliant. See [Frankfurter's documentation](https://www.frankfurter.app/).

### Chart.js & Luxon (Offline)

We use Chart.js and Luxon libraries for displaying charts. These are bundled with the extension and run entirely offline in your browser.

## Children's Privacy

This extension is not intended for children under 18. Prolific itself requires users to be 18 or older.

## Changes to This Policy

We may update this privacy policy from time to time. We will notify users of any material changes by:

- Updating the "Last Updated" date at the top of this policy
- Including update notes in the extension's release notes

## Data Retention

- Data is retained indefinitely in your browser until you delete it
- Archived studies are automatically purged after 7 days
- You can clear all data at any time by uninstalling the extension

## Compliance

This extension complies with:

- **GDPR** (General Data Protection Regulation)
- **CCPA** (California Consumer Privacy Act)
- **Chrome Web Store Developer Program Policies**
- **Firefox Add-ons Policies**

## Open Source

This extension's code is available for review. You can verify our privacy claims by inspecting the source code.

## Contact

If you have questions or concerns about this privacy policy or how your data is handled:

- **GitHub Issues**: https://github.com/ne-mshop/prolific-study-tracker/
- **Email**: ne.mshop@gmail.com

## Consent

By installing and using Prolific Study Tracker, you consent to this privacy policy.
