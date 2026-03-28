# hisaab.

> **हिसाब** — Your personal finance tracker. No accounts. No servers. No bank login. Just your data, on your device.

**[→ Open the app](https://metapan94.github.io/hisaab)**

---

## What is Hisaab?

Hisaab is a personal finance tracker built for people who want full control over their financial data without trusting it to a third-party server. Upload CSV exports from your bank or credit card, and Hisaab automatically categorizes your transactions, detects duplicates, learns your corrections, and shows you trends over time.

No account needed. No subscription. No ads. Everything runs in your browser.

---

## Features

- **Universal CSV import** — works with Capital One, Bank of America, Chase, Apple Card, Amex, Discover, and most other bank exports
- **Smart categorization** — automatically categorizes transactions using merchant keywords. Fixes a wrong category once and Hisaab remembers it forever
- **Learned rules engine** — every manual correction trains the app. Future imports with the same merchant are auto-categorized
- **Duplicate detection** — safely re-upload the same CSV without double-counting. Deduplication runs automatically
- **CC payment filtering** — Apple Card payments, Synchrony, Citi autopay, and other CC-to-bank transfers are excluded automatically
- **Trends** — 6-month spending trends by category with clickable legend to isolate any category
- **Insights** — anomaly detection, month-over-month comparisons, savings rate
- **Refund review** — dedicated page to review and reclassify credits and refunds
- **Goals** — savings goal tracker with progress bars
- **Backup & restore** — export your data as JSON, save to iCloud Drive or Dropbox, restore anytime
- **Works offline** — no internet connection required after the page loads

---

## Supported banks

| Bank / Card | Format |
|---|---|
| Capital One | Debit / Credit columns |
| Bank of America | Signed amounts (checking & savings) |
| Chase | Signed amounts (checking & credit card) |
| Apple Card | Signed amounts |
| American Express | Signed amounts |
| Discover | Signed amounts |
| Citi / Best Buy | Signed amounts |
| Amazon / Synchrony | Signed amounts |
| Wells Fargo | Signed amounts |
| Most other banks | Auto-detected |

---

## How to use

1. Open the app at **[metapan94.github.io/hisaab](https://metapan94.github.io/hisaab)**
2. Go to **Import** → upload a CSV export from your bank
3. Select your bank from the dropdown and confirm the import
4. Browse **Dashboard**, **Transactions**, **Categories**, **Trends**, and **Insights**
5. Click any transaction to fix its category — the app learns and applies the fix to all future imports
6. Go to **Backup** to export your data as a JSON file and save it to iCloud Drive or anywhere you like

---

## How to export a CSV from your bank

| Bank | Steps |
|---|---|
| **Capital One** | Account activity → Download → CSV |
| **Bank of America** | Accounts → Download transactions → CSV |
| **Chase** | Accounts → Download account activity → CSV |
| **Apple Card** | Wallet app → card → Transactions → Export |
| **Amex** | Statements → Download → CSV |
| **Discover** | Activity → Download → CSV |

---

## Privacy

This is a **static HTML file**. There is no server, no database, no backend of any kind.

- Your financial data is stored in your browser's `localStorage` — it never leaves your device
- No data is ever transmitted anywhere
- No analytics, no tracking, no third-party scripts except Chart.js (loaded from cdnjs) and Google Fonts
- You can open the source and verify this yourself

**To use on multiple devices:** Go to Backup → Export backup (.json) → save the file to iCloud Drive → on your other device, go to Backup → Restore from backup.

---

## Tech

- Pure HTML, CSS, and vanilla JavaScript — no frameworks, no build step
- [Chart.js](https://www.chartjs.org/) for charts (MIT license)
- [Sora](https://fonts.google.com/specimen/Sora) + [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) from Google Fonts

---

## Feedback

Found a bug? Bank CSV not parsing correctly? Have a feature idea?

Open an [issue](https://github.com/metapan94/hisaab/issues) and I'll take a look.

---

## License

MIT — free to use, fork, and modify.

---

*Built by [@metapan94](https://github.com/metapan94)*
