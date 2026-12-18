# Wally at a glance

Start here for any question about the Wally app. The other files go deeper:

| File | Covers |
|---|---|
| records.md | The tabs, adding a record (keypad, category, wallet, currency, date and time, comment), editing, deleting, planned payments, Home (periods, ring, Details, Compare, filters), History (views, sort, filters, search, record details, selecting several) |
| money.md | Budgets and alerts, recurring records, wallets and balances, categories and subcategories, debts, transfers, currencies and exchange rates (own rates), profiles |
| data-and-settings.md | Platforms and languages, the Settings map, Google Drive sync and its error messages, export (Wally backup, Excel, CSV), import, deleting the account, reminders, sound, theme, language, main currency, onboarding, tutorial hints, widgets, shortcuts and Siri |
| imports.md | Automatic import: bank notifications on Android and on iPhone with iOS 27, Apple Pay on earlier iPhones, duplicates, moving banks between phones, sorting purchases, shops and services, troubleshooting |
| connector.md | The "Wally: Budget Tracker" connector for ChatGPT, Claude and Claude Code: connecting, sync timing, every tool and its limits, errors |

## What Wally is

- **Wally: Budget Tracker** (official name Watch My Wallet) is a personal budget and expense tracker for **Android 7.0+** and **iPhone with iOS 16+**. One app for both; no web, desktop, tablet-specific, Apple Watch or Wear OS version.
- **Free**: no subscription, no paid tier, no in-app purchases, no ads. Every feature is free. Nothing is locked, so there is no trial.
- **No account needed** to start. Records are kept on the phone and work fully offline.
- **Languages (12)**: English, Russian, Ukrainian, German, Spanish, French, Portuguese (Brazil), Turkish, Latvian, Estonian, Indonesian, Hindi. "System default" follows the phone; other phone languages fall back to English.
- Made in Latvia by independent developer Aleksandrs Vozņarskis. Website https://www.watch-my-wallet.com, download links https://www.watch-my-wallet.com/go. Support: **support@watch-my-wallet.com**, or in the app Settings → Support → **Help & Feedback**. There is no in-app chat.
- Several other apps are called "Wally" (Wally - Smart Personal Finance and its WallyGPT, Wally: Simple Budget Tracker, the self-hosted Wally Expense Tracker). They are different apps by other developers.

## Privacy in one paragraph

Records live on the phone. With sync turned on, an AES-256 encrypted copy is kept in the hidden app folder of the user's **own Google Drive**; Wally can't see other Drive files, and no Wally server stores financial records. Bank notifications are read on the phone and never leave it. Usage statistics and crash reports (Firebase) are sent only with the user's consent, asked at first run and changeable in Settings → Legal. Data is never sold or used for ads. Full text: https://www.watch-my-wallet.com/privacy-policy.html

## The app's tabs

The bottom bar has icons only: **Home** (the period's balance, category ring and totals), **History** (all records), the round **+** (add a record), **Wallets** (segments **Balance**, **Budget**, **Debts**; banks are reached from a wallet's card) and **Settings**.

## Can Wally…? (quick answers)

| Question | Answer | More in |
|---|---|---|
| Sync Android and iPhone? | Yes, free: connect the same Google account on both phones | data-and-settings.md |
| Share a budget with a partner? | Yes, if both phones connect the **same** Google account; profiles show who spent what. Two different Google accounts can't share a budget | data-and-settings.md, money.md |
| Sync through iCloud, Dropbox or an e-mail login? | No, Google Drive only | data-and-settings.md |
| Work offline? | Yes; sync and exchange rates catch up when online | data-and-settings.md |
| Connect to my bank? | Not with a bank login (no open banking). It records new card payments from the banking app's notifications (Android; iPhone with iOS 27+) or Apple Pay (iPhone with iOS 16–26) | imports.md |
| Import my old bank history or a bank statement (PDF, CSV, OFX)? | No. Only new purchases are imported; Import reads Wally backups and tables in Wally's own layout | imports.md, data-and-settings.md |
| Import from another budget app? | Not directly; only after rearranging the data into Wally's table layout | data-and-settings.md |
| Several wallets and currencies? | Yes, unlimited wallets, each in its own currency; 150+ currencies and crypto with automatic daily rates, or your own typed rate | money.md |
| Historical exchange rates? | No; totals convert at the current rate. A record keeps the amount converted when it was saved | money.md |
| Budgets with alerts? | Yes: weekly, monthly, yearly or custom dates, for all spending or one category, all wallets or one; alerts at 80 % and 100 % | money.md |
| Budget rollover, income budgets, payday-based months? | No | money.md |
| Recurring payments? | Yes; added on their day when the app is opened. No reminder before a payment is due | money.md |
| Skip one recurring payment? | Delete that payment: the repeat goes on. In 3.5 and earlier the latest payment, once deleted, comes back; fixed in 3.6 | money.md |
| Debts and loans? | Yes: I owe / Owed to me, payments, what's left. No interest or due-date reminders | money.md |
| Subcategories? | Yes, two levels; 583 icons, 65 colours | money.md |
| Split one payment across categories, tags, receipt photos, location? | No | records.md |
| Calculator in the amount field? | No | records.md |
| Undo a deletion? | Not in the app (no trash). Through the connector, deleted records can be restored within 30 days | records.md, connector.md |
| Bulk edit in History? | No, only bulk delete | records.md |
| Export to Excel or CSV? | Yes (records only; no transfers). A **Wally** backup file holds everything and can have a password | data-and-settings.md |
| Export to PDF, or one wallet/date range only? | No | data-and-settings.md |
| Automatic backup? | Yes, every sync while Google Drive is connected | data-and-settings.md |
| App lock with PIN or Face ID? | No | data-and-settings.md |
| Home-screen widget? | No. Android has an "Add record" icon shortcut; iPhone has a quick action and Shortcuts/Siri actions that open a new record | data-and-settings.md |
| Voice entry ("Hey Siri, I spent 5 on coffee")? | No; Siri can only open the record sheet. The ChatGPT/Claude connector takes records in plain words | data-and-settings.md, connector.md |
| Dark mode? | Yes: Settings → General → Appearance | data-and-settings.md |
| 12/24-hour time? | Follows the phone's clock setting; no in-app switch | data-and-settings.md |
| Replay the tutorial hints? | No | data-and-settings.md |
| Use it from ChatGPT or Claude? | Yes, free, with the Google account the phone syncs with | connector.md |
| Move real money or pay bills? | Never. Wally only records; transfers are bookkeeping | money.md |

## Version-dependent answers

The app changes often. These facts were taken from the app's code in December 2026 (version 3.5 and the changes made after it), so a phone on an older version may differ. When the user describes something these files don't cover, or the app behaves differently, say what the files say, mention that their version may differ, ask for the version line at the bottom of Settings ("Wally <version> (<build>)") and point them to support@watch-my-wallet.com.
