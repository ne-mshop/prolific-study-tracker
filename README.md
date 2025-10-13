# 📊 Prolific Study Tracker

> A powerful browser extension to track your Prolific studies, earnings, and completion rates with beautiful charts and analytics.

[![Chrome Web Store](https://img.shields.io/badge/Chrome-Extension-green?logo=google-chrome)](https://chrome.google.com/webstore/detail/YOUR_EXTENSION_ID) [![Firefox Add-ons](https://img.shields.io/badge/Firefox-Add--on-orange?logo=firefox)](https://addons.mozilla.org/firefox/addon/YOUR_ADDON_ID)

---

## ✨ Features

### 📈 **Comprehensive Dashboard**

- **Daily Earnings Chart**: See your earnings broken down by day for the current month
- **Monthly Earnings Chart**: Track your earnings over the past 24 months
- **Status Breakdown**: Visual pie chart showing Approved vs Awaiting Review earnings
- **Date-by-Date Table**: Detailed table of earnings for each date

### 📋 **Study Management**

- **Pending Tab**: Track studies you haven't started yet
  - See reward, estimated rate, duration, and places left
  - Highlight high-paying studies (configurable threshold)
  - Hide low-paying studies (configurable threshold)
  - Sort by any column (title, reward, rate, duration, etc.)
  - Open all studies in background tabs
- **Ignored Tab**: Keep track of studies you've deliberately skipped

  - Same features as Pending tab
  - Easily move studies between Pending and Ignored

- **Completed Tab**: View your submission history

  - See base reward, adjustments, bonuses, and screened-out payments
  - Compare estimated rate vs. actual rate (based on your completion time)
  - Color-coded rate indicators (green = faster than expected, red = slower)
  - Track submission status (Awaiting Review, Approved)

- **Archived Tab**: Automatically stores removed studies
  - Studies removed for being full, cancelled, or not found
  - Auto-purges entries older than 7 days
  - Option to restore or permanently delete

### 💰 **Smart Badge**

Display your earnings on the extension icon badge:

- Today's Earnings
- This Week's Earnings
- This Month's Earnings
- This Year's Earnings
- Last 7 Days
- Last 30 Days
- Or turn it off

### 🌍 **Multi-Currency Support**

- GBP (£), USD ($), EUR (€)
- Live exchange rates (optional, requires permission)
- Automatic currency conversion for all earnings

### 📥 **Import Past Submissions**

- Import your complete submission history from Prolific
- Specify page range (e.g., pages 1-10)
- Automatically avoids duplicates
- Supports all submission statuses (Approved, Awaiting Review, Screened Out, Returned)

### 🎯 **Advanced Filtering**

- **Highlight High Rates**: Highlight studies above a certain rate (e.g., £10/hr)
- **Show Only High Rates**: Hide studies below a certain rate (e.g., £5/hr)
- Visual notification icon shows when filters are active
- Notification sounds respect your filter settings

### ⚙️ **Customization**

- Set your Prolific participant ID
- Choose display currency
- Configure badge display
- Set highlight and filter thresholds
- Resizable and draggable modal
- Position and size persist across sessions

---

## 🚀 Installation

### Chrome Web Store

1. Visit the [Chrome Web Store page](https://chrome.google.com/webstore/detail/YOUR_EXTENSION_ID)
2. Click "Add to Chrome"
3. Click "Add extension" to confirm

### Firefox Add-ons

1. Visit the [Firefox Add-ons page](https://addons.mozilla.org/firefox/addon/YOUR_ADDON_ID)
2. Click "Add to Firefox"
3. Click "Add" to confirm

### Manual Installation (Development)

#### Chrome

1. Download or clone this repository
2. Open Chrome and go to `chrome://extensions/`
3. Enable "Developer mode" (toggle in top-right)
4. Click "Load unpacked"
5. Select the extension directory

#### Firefox

1. Download or clone this repository
2. Open Firefox and go to `about:debugging#/runtime/this-firefox`
3. Click "Load Temporary Add-on"
4. Select the `manifest.json` file

---

## 📖 How to Use

### First-Time Setup

1. Click the extension icon to open the tracker
2. Go to the **Settings** tab
3. Enter your Prolific participant ID (found in your Prolific account settings)
4. Choose your preferred currency
5. (Optional) Configure badge display and highlighting preferences

### Tracking Studies

The extension automatically tracks studies as you browse Prolific:

- New studies are added to the **Pending** tab
- Studies you start are tracked until completion
- Completed studies move to the **Completed** tab
- Studies that become unavailable are archived

### Importing Past Submissions

1. Go to the **Settings** tab
2. Scroll to "Import Past Submissions"
3. Enter the page range (e.g., 1 to 5)
4. Click "Import"
5. Wait for the import to complete (you'll see progress in the log)

### Managing Studies

- **Mark as Ignored**: Right-click study → "Ignore" (or use action button)
- **Mark as Completed**: Click "✔ Completed" when you finish a study
- **Refresh Status**: Click "Refresh" to update study statuses from Prolific's API
- **Archive**: Studies are automatically archived when they're no longer available
- **Restore**: Click "Restore" on archived studies to move them back to Pending

### Using Filters

In the **Pending** or **Ignored** tabs:

1. Check "🔔 Show studies with a rate higher than X" to hide low-paying studies
2. Check "Highlight studies with a rate of X or higher" to highlight high-payers
3. The highlight rate is always ≥ the show rate (automatically adjusted)

---

## 🎨 Screenshots

### Dashboard

![Dashboard Screenshot](screenshots/dashboard.png) _Track your earnings with beautiful charts_

### Pending Studies

![Pending Studies Screenshot](screenshots/pending.png) _Manage available studies with filtering and highlighting_

### Completed Studies

![Completed Studies Screenshot](screenshots/completed.png) _View your submission history with actual completion rates_

### Settings

![Settings Screenshot](screenshots/settings.png) _Customize your tracking experience_

---

## 🔒 Privacy

**Your privacy is our top priority.**

- ✅ All data stored **locally** in your browser
- ✅ No data sent to external servers (except Prolific's API when you import)
- ✅ No analytics or tracking
- ✅ No personal data collection
- ✅ Open source code (you can verify)

See our full [Privacy Policy](PRIVACY.md) for details.

---

## 🛠️ Technical Details

### Permissions

**Required:**

- `storage` - Store your preferences and study data locally
- `scripting` - Inject the tracker UI into Prolific pages
- Host access to `app.prolific.com` - Read study information from the page

**Optional:**

- Host access to `api.frankfurter.app` - Fetch live exchange rates (only if you enable this feature)

### Technologies Used

- **Manifest V3** - Latest extension standard
- **Chart.js** - Beautiful, responsive charts
- **Luxon** - Date/time handling
- **Vanilla JavaScript** - No heavy frameworks, fast and lightweight

### Browser Compatibility

- ✅ Chrome 88+
- ✅ Firefox 109+
- ✅ Edge 88+ (Chromium-based)
- ✅ Brave, Vivaldi, Opera (Chromium-based)

### Data Storage

All data is stored in `localStorage` under the key `prolific_study_tracker`:

- Study log
- User preferences
- Archived studies
- Exchange rate cache
- Modal state (size/position)

---

## 🐛 Known Issues

- **Import in Incognito Mode**: May not work due to browser localStorage restrictions
- **Very Large Imports**: Importing 50+ pages at once may be slow (we recommend batches of 20)

---

## 📝 Changelog

### v1.0.0 (2025-10-11)

- 🎉 Initial release
- ✨ Dashboard with daily/monthly charts
- ✨ Study tracking (Pending, Ignored, Completed, Archived)
- ✨ Import past submissions
- ✨ Multi-currency support
- ✨ Badge display
- ✨ Advanced filtering and highlighting
- ✨ Customizable settings

---

## 🤝 Contributing

Contributions are welcome! If you'd like to contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Setup

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/prolific-study-tracker.git

# Navigate to the directory
cd prolific-study-tracker

# Load the extension in your browser (see Manual Installation above)
```

---

## 💬 Support

### Need Help?

- 📖 Check the [FAQ section](#faq) below
- 🐛 [Report a bug](https://github.com/YOUR_USERNAME/prolific-study-tracker/issues)
- 💡 [Request a feature](https://github.com/YOUR_USERNAME/prolific-study-tracker/issues)
- 📧 Email: your-email@example.com

### FAQ

**Q: Why isn't the extension showing my studies?**  
A: Make sure you're on app.prolific.com and logged in. The extension only works on Prolific's website.

**Q: Can I use this on mobile?**  
A: No, browser extensions are only available on desktop browsers.

**Q: My earnings don't match Prolific's dashboard exactly. Why?**  
A: Minor differences can occur due to:

- Exchange rate differences (if using a different currency)
- Timing of when data was fetched
- Rounding differences

**Q: Is this extension affiliated with Prolific?**  
A: No, this is an independent, community-created tool. It is not officially endorsed by or affiliated with Prolific.

**Q: Will using this extension get me banned from Prolific?**  
A: No. The extension only reads publicly available data from the Prolific website and uses Prolific's official API. It doesn't automate actions or violate Prolific's terms of service.

**Q: How do I reset all my data?**  
A: Simply uninstall the extension, or go to your browser's developer tools → Application/Storage → Local Storage → app.prolific.com and delete the `prolific_study_tracker` key.

**Q: The import isn't working. What should I do?**  
A: Make sure you're logged into Prolific and try a smaller page range first (e.g., 1-5). If it still doesn't work, check the browser console (F12) for error messages.

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [Prolific](https://www.prolific.com/) - For providing an excellent platform for research participation
- [Chart.js](https://www.chartjs.org/) - For beautiful charts
- [Luxon](https://moment.github.io/luxon/) - For date/time handling
- [Frankfurter](https://www.frankfurter.app/) - For free exchange rates API

---

## ⚠️ Disclaimer

This extension is not affiliated with, endorsed by, or sponsored by Prolific. All product names, logos, and brands are property of their respective owners.

Use this extension at your own risk. While we strive to ensure accuracy, we cannot guarantee that all data will be 100% accurate at all times.

---

<p align="center">
  Made with ❤️ for the Prolific community
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-how-to-use">How to Use</a> •
  <a href="#-privacy">Privacy</a> •
  <a href="#-support">Support</a>
</p>
