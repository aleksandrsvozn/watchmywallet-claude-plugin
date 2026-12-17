# Settings, sync, backup and first run

UI labels are the exact English ones; other languages show the same items translated.

---

## 0. Platforms and languages

- **Android**: Android 7.0 or newer (minSdk 24).
- **iPhone**: iOS 16.0 or newer. Some bank-notification features need iOS 27 (imports.md).
- **No web version, no desktop app, no tablet-specific app.** It is one app for Android and iPhone. The data can also be reached from ChatGPT or Claude through the Wally connector (connector.md).
- **App languages (12)**, chosen in Settings → General → Language: System default, English, Русский, Español, Português (Brasil), Français, Deutsch, Indonesia, Türkçe, हिन्दी, Latviešu, Eesti, Українська. "System default" follows the phone's language. Phone languages outside this list fall back to English.
- **Tabs at the bottom**: Home, History, Wallets, Settings.


---

## 1. The Settings screen: full map, top to bottom

Open the **Settings** tab (last tab in the bottom bar). The title reads **Settings**. Sections in order:

1. **Account card** (no section title)
   - Signed out, it shows: **Shared budget** / "With family or across your phones", with a **Connect** button. Under the card: "Phones using the same Google account keep one shared budget. Your records stay in your own Google Drive."
   - Signed in, it shows the first letter of your e-mail, your Google e-mail, and a status line such as **Google Drive · Synced: 5 min ago**. The line turns red when a sync failed.
   - Tapping it while signed in opens **Profiles**, the accounts sheet (section 3).
2. **General**
   - **Sound** (switch)
   - **Vibration** (switch)
   - **Language** (shows the current language)
   - **Notifications** (shows "Off" or "N per day")
   - **Appearance** (shows Light / Dark / System)
   - **Main currency**
   - Under the group, the exchange-rate status: "Rates updated: <date>", "Rates outdated: <date>" (red), "No rates available" (red), or "Syncing rates" while rates load.
3. **Data**
   - **Banks**: bank-notification and Apple Pay sources (imports.md)
   - **Categories**: opens the category editor
   - **Repeatable records**: lists recurring payments and recurring transfers, with a count
   - **Export**
   - **Import**
   - **ChatGPT and Claude**
   - Under the group: "Backup, Excel or CSV" and "Restore or merge data from a backup".
4. **Support**
   - **Rate Wally**: opens the app's store page
   - **Help & Feedback**: opens your mail app with a message to support@watch-my-wallet.com, subject "Wally support"
5. **Legal**
   - **Usage statistics and crash reports** (switch). Caption: "Sent to the developer through Google Firebase".
   - **Privacy Policy**: opens in the app (https://www.watch-my-wallet.com/privacy-policy.html)
   - **Terms and Conditions**: opens in the app (https://www.watch-my-wallet.com/terms-of-service.html)
6. **Red button, set apart from the rest**
   - **Delete account** while signed in to Google Drive. Signed out, it reads **Delete all data & reset**. See section 6.
   - Under it, the app version: "Wally <version> (<build>)". Ask users for this line when they report a problem.

Not in Settings (users often look for these there):
- **Category grid size** (icons per row): category editor header (section 10).
- **12/24-hour time**: there is no setting. It follows the phone (section 10).
- **Replay the tutorial hints**: no such option (section 12).


---

## 2. Google Drive sync ("Shared budget")

### What it does
- Wally stores everything on the phone. When you connect a Google account, it also keeps an **encrypted copy in that account's own Google Drive**, in Drive's hidden app-data folder. No Wally server stores your records.
- Every phone (Android or iPhone, in any mix) connected to the **same Google account** shares one budget: records, wallets and the rest sync between them automatically.
- The same Drive copy is your backup. A new phone, or a reinstall, gets everything back by connecting the same Google account.

### How to turn it on
1. Settings → tap the **Shared budget** card (or its **Connect** button).
2. A dialog titled **Shared budget** explains the feature and states what is stored (your e-mail, profile names and financial records in the Drive app-data folder) and how to remove it. Tap **Agree and connect** (or **Cancel**).
3. Google's sign-in screen opens. Pick the account. **On Google's consent screen, make sure the box that lets Wally access Google Drive is ticked.**
4. The card now shows your e-mail and "Google Drive · Syncing", then "Synced: …". The first sync starts by itself.

Other ways to connect: onboarding ("I already use Wally", the Google Drive step) and Settings → **ChatGPT and Claude** → **Connect Google**.

### What is synced
Synced (shared by all phones on the account): records (expenses, income, transfers), wallets, categories and subcategories, profiles, budgets, debts, repeatable records and recurring transfers, merchant/category rules learned from imports, "this is income/expense" rules for bank notifications, the bank sources list, typed exchange rates and downloaded rates.

**Not synced (each phone keeps its own):** main currency, language, appearance (theme), reminders and their times, Sound and Vibration, icons per row in the category grid, the selected profile, screen filters, and the analytics answer. Bank-notification reading also works only on the phone that receives the notifications. It then syncs the records it made.

### When sync runs
- When the app opens or comes back to the screen (at most once a minute).
- About 1 second after any change to records, including imported purchases. If the record sheet is open, it waits until the sheet closes.
- **Pull down the list in History** (only while signed in) to sync now.
- Settings → ChatGPT and Claude → **Sync now**.
- **Background**: on iPhone, iOS may run a background refresh (requested every 15 minutes or more; iOS decides when, and it may not run at all). Android has no periodic background sync. On Android, a sync is queued after a change and retried automatically if it fails, including after the app is closed.
- Changes made on another phone or in ChatGPT/Claude **appear on this phone only after this phone syncs** (open the app, or pull down in History).

### How conflicts are resolved
Changes are merged row by row; the latest change to the same item wins. Deleting is also a change that syncs. Two phones editing **different** records never overwrite each other. If the same record was edited on two phones before they synced, the later edit wins.

### Sync status messages (on the account card and in the ChatGPT and Claude sheet)

| Message | Meaning | What the user does |
|---|---|---|
| Syncing | A sync is running | Wait |
| Synced: <time> | Last sync succeeded | Nothing |
| Couldn't sync, will try again later | A temporary problem (usually no internet) | Nothing; check the connection. It retries by itself. |
| No access to Drive, tap to fix | Google signed you in, but the box giving Wally Drive access was not ticked | Tap → dialog "Wally needs access to Google Drive" → **Give access** → sign in again and tick the Drive box |
| Google sign-in expired, tap to sign in | Google ended Wally's sign-in on this phone (Google stops renewing it), so syncing stopped | Tap → "Sign in to Google again" → **Sign in** with the **same** Google account. "Nothing on this phone will be lost." |
| Google storage is full, tap to fix | The Google account's storage (shared by Drive, Gmail and Google Photos) is full, so this phone's changes can't be uploaded | Tap → "Your Google storage is full" → **Free up space** (opens Google's storage page, one.google.com/storage). Once there is room, Wally syncs again by itself. |

Notes on "storage full": Wally still downloads changes from Drive, but **this phone's new records stay only on this phone** until space is freed. Two phones on that account will not see each other's new records.

The dialogs also offer **Not now**.

### Signing out
Settings → tap the account card → **Profiles** sheet → **Sign out of account** (red text at the bottom).
- Sync stops. **Data on the phone stays. The copy on Drive stays.**
- Profiles are hidden in Settings while signed out (they are managed only from the account sheet).
- If sign-out fails: toast "Couldn't sign out of Google. Try again."
- To revoke Wally's Google access completely, also remove Wally in your Google Account's security / third-party access settings (the disclosure mentions this).

### Switching Google accounts
There is no "switch account" button: sign out, then **Connect** again with the other account. Wally then syncs the phone's current data with the new account's Drive copy (the two are **merged**, nothing is replaced). If you want a clean start on the new account, export a backup first, then use **Delete all data & reset** before connecting.

### When the account was deleted on another phone
If the account was deleted on another phone (Settings → Delete account), this phone shows **Account deleted** at its next sync: "This account was deleted from another device. Would you like to keep the local data on this device?"
- **Keep data**: signs this phone out of Google. Its data stays on the phone only.
- **Delete data**: signs out and erases everything on this phone. The app returns to onboarding, as if freshly installed. Error: "Couldn't delete the data on this device. Try again."
- Connecting Google Drive again on any phone starts the account over (the deletion mark is removed).

### Troubleshooting
- *"My two phones don't show the same records"* → both phones must be connected to the **same Google account** (compare the e-mail on the card). Open the app on both, or pull down in History. Check that neither card shows a red message. "Google storage is full" on one phone is the most common cause.
- *"Records I added in ChatGPT/Claude aren't in the app"* → they arrive at the next sync: open the app or pull down in History.
- *"Login failed" under the card* → sign-in did not complete (cancelled, no internet, Google Play services issue). Try again.
- *"I reinstalled / got a new phone"* → install Wally, choose **I already use Wally** on the first screen → **Connect Google Drive** with the same account. Or later: Settings → Shared budget → Connect.
- *"I connected but nothing came back"* → wrong Google account (data is per account), or that account never had sync turned on (then there is no Drive copy). A file backup (section 5) is the only other way back.
- *"Can I see the backup in my Drive?"* → No. It lives in Drive's hidden app-data folder and does not appear among your files. Google Drive's settings ("Manage apps") show that hidden app data exists and can delete it.

### Cannot do
- Sync without a Google account (no iCloud, Dropbox, e-mail login or Wally server account). Older iPhone versions offered "Sign in with Apple", which never synced.
- Share a budget between **different** Google accounts. Partners/family must connect the **same** Google account on every phone, and can use **profiles** to tell who spent what.
- Share only some wallets with another person. Everything in the account is shared.
- See the sync data on a computer or the web (except through ChatGPT/Claude).
- Force a background sync schedule on Android.


---

## 3. Profiles (who spent what)
Profiles are explained in money.md (Profiles). The **Profiles** sheet opens from the account card while signed in; **Sign out of account** is at its bottom (see Signing out above).

---

## 4. Export (Settings → Data → Export)

Sheet **Export data**. Pick a format:

| Format | Caption | What it contains |
|---|---|---|
| **Wally** (default) | "Saves all your data. Can be password-protected" | A full backup: everything that syncs (records, wallets, categories, budgets, debts, profiles, repeats, rules, rates). File name `Wally_backup_<date>.wmwbackup`. |
| **Excel** | "Only history records are saved" | `Wally_<date>.xlsx`, records grouped by month (a title row per month), newest first. |
| **CSV** | "Only history records are saved" | `Wally_<date>.csv`, same rows with a Month column first. |

**Table columns (Excel/CSV)**: (CSV only: Month) · Date (dd.MM.yyyy) · Time · Type (Expense/Income) · Category · Amount (expenses negative) · Currency · Comment · Main category (the parent of a subcategory, empty otherwise). Column names and type words follow the app's language.
- Included: records of **all wallets and all profiles**. Excluded: deleted records, **transfers**, and starting balances. A record whose category was deleted keeps the category's name.
- **Password** (Wally format only): turn on **Protect with password**, then enter **File password** and **Confirm password**. "Use at least 8 characters. The password cannot be recovered." "Only someone who knows this password can import the file." Errors: "Use at least 8 characters", "Passwords do not match".
- Buttons: **Download** (Android: system "save as" dialog; iPhone: save to Files) or **Share** (system share sheet: mail, messengers, Drive…). Toasts: "File saved", "Share menu opened"; errors: "Couldn't save the backup", "Couldn't open the share menu".
- Phone-only settings (reminders, theme, language, main currency, sound) are **not** in the backup.
- **Cannot do**: export to PDF; export a date range, one wallet or one profile only (the table always holds all records); include transfers in Excel/CSV; schedule automatic file backups (Google Drive sync is the automatic backup); recover a forgotten backup password.


---

## 5. Import (Settings → Data → Import)

Tap **Import** and pick a file. Wally recognises the file type by its content, not its name, so a file renamed by a messenger still works.

### A Wally backup (.wmwbackup)
1. If it has a password, the sheet **Import data** asks for **File password** → **Unlock file**. A wrong password gives "Wrong password or damaged backup file".
2. The sheet shows "Selected file: …" and "Backup from <date> · N records".
3. **A phone that is empty and not signed in** takes the backup straight away.
4. **Otherwise** (the phone has your data or is signed in to Google): "You already have data in Wally. Merge it with the backup or replace it with the backup."
   - **Merge**: combines the backup with what is on the phone; the newer version of each item wins. Then it syncs to Drive if connected. Nothing is lost.
   - **Replace**: the backup takes the place of everything. A second question follows, **Replace all data?**:
     - not signed in: "Everything on this phone will be replaced with the backup. This can't be undone."
     - signed in: "Everything on this phone **and in Google Drive** will be replaced with the backup. This can't be undone." (Other phones on the account then receive the replaced data.)
   - Records saved on the phone while the import ran are kept.
5. Done: "Data imported successfully".

Errors: "This backup format is not supported", "Update WatchMyWallet to import this backup" (the backup was made by a newer app version: update the app), "Couldn't read the selected file", "Couldn't complete the operation". Files over 128 MB are refused.

### An Excel (.xlsx) or CSV table
- Built for **tables exported from Wally** (including from a phone in another language). Wally reads columns **by position**, in the export's order: Date, Time, Type, Category, Amount, Currency, Comment, (optional) Main category. A CSV has Month in front. Dates as dd.MM.yyyy or yyyy-MM-dd. CSV with `,` or `;` separators both work.
- The sheet shows "Found N new records" and "They will go to the "<wallet>" wallet" (the main/selected wallet; one is created if there are none), then **Add**. Done: "Added N records".
- Rows already in Wally (same minute, amount, currency, type and category, in any wallet) are skipped: "All records from the file are already in Wally". Importing the same file twice therefore adds nothing the second time.
- Unknown categories are created. Subcategories are placed under the named main category.
- "N rows couldn't be read and will be skipped": bad date, amount or currency in those rows.
- "N records are in a currency without a rate: they count as 0 in the balance until a rate arrives."
- "Couldn't read the table: it isn't a file from Wally": the layout doesn't match.
- **Tables from other apps or banks**: only if the user rearranges the columns into Wally's order and format (the easiest way: export a CSV from Wally and copy the rows into it). There is no column mapping, so a bank's or another app's export will usually be refused or misread.
- All rows go into **one wallet** and the currently selected profile. A table cannot restore wallets, budgets, transfers or balances: use the Wally backup format for that.

### Cannot do
- Import directly from other budget apps (no converters), from bank statements (PDF/OFX/QIF/MT940), or from a bank's own CSV layout.
- Undo a **Replace** (export a backup first).
- Pick the target wallet for a table import (it goes to the main wallet; move records afterwards).


---

## 6. Delete account / Delete all data & reset

Settings → bottom red button.

### "Delete account" (shown while signed in to Google Drive, or on older iPhones signed in with Apple)
Dialog "Delete account?": "This will permanently delete your account, erase all cloud data, and remove all local data from this device. This action cannot be undone." → **Delete**.

What happens, in order:
1. Wally writes an "account deleted" mark on Drive and **erases its data from your Google Drive**. If this fails (e.g. no internet): "Couldn't delete your data from Google Drive. Check your internet connection and try again. Nothing on this phone was deleted." Nothing else happens; try again.
2. Wally's sign-in record for you is removed, and the phone is signed out. **Your Google account itself is NOT deleted**; only Wally's data in it.
3. Everything on this phone is erased: all records, wallets, categories, budgets, etc. All settings reset too (reminders, language, theme, main currency, sound/vibration back on, 3 icons per row, filters, analytics answer). The app returns to onboarding as if freshly installed.
4. Other phones on the account get the **Account deleted** question (Keep data / Delete data) at their next sync (section 2).

### "Delete all data & reset" (shown when not signed in)
Dialog "Delete all data?": "This will permanently delete all local data from this device and reset the app. This action cannot be undone." → **Delete**. Erases everything on this phone and resets all settings, as step 3 above. Nothing elsewhere is touched. A Drive copy from an earlier sign-in, if any, stays.

Tips for support:
- Suggest **Export → Wally** first if there is any chance the user wants the data later.
- To delete one profile, use Profiles → edit → Delete (records stay).
- There is no "Recently deleted" or trash in the app. A deleted account cannot be restored, except from an exported backup file.
- Uninstalling the app or clearing app data removes the phone's data but **not** the Drive copy.


---

## 7. ChatGPT and Claude (Settings → Data → ChatGPT and Claude)
The in-app sheet and the connector itself are explained in connector.md.

---

## 8. Notifications: reminders, sort-purchases reminder, budget alerts

### Daily reminders
- **Where**: Settings → General → **Notifications** (value "Off" or "N per day").
- Sheet **Notifications**:
  - **Reminders** switch. Turning it on asks for the system notification permission if needed.
  - **Per day**: 1 to 5 (− / + stepper).
  - **Notification times**: one row per reminder ("Reminder 1", "Reminder 2", …). Tap a time to change it on a time wheel. Times show in the phone's 12/24-hour format.
- Default times when adding reminders: 1 → 19:00; 2 → 10:00, 19:00; 3 → 09:00, 14:00, 19:00; 4 → 09:00, 12:00, 15:00, 19:00; 5 → 08:00, 11:00, 14:00, 17:00, 20:00. Times you already set are kept when you change the count.
- Reminders ring every day at those times, with a rotating friendly text (e.g. "Time to log expenses!"). They are per phone, not synced. On Android they are set again after a phone restart.
- If the system permission is off, the sheet shows "Notifications are disabled in device settings" and the switch can't stay on. **Fix**: allow notifications for Wally in the phone's Settings, then come back. If reminders fail to save: toast "Couldn't set the reminders. Try again."

### "Sort your purchases?" (evening reminder)
- Applies only if bank notifications / Apple Pay create purchases on this phone. **The day's last reminder** then becomes "Sort your purchases?" / "N purchases came in today without a category. Takes a couple of minutes", but only when such purchases came in since the previous evening's reminder. Tapping it opens purchase sorting. With no such purchases, the plain reminder rings.
- The Notifications sheet then shows: "If purchases came in without a category, the day's last reminder will ask you to sort them".
- After a bank is connected while reminders are off, Wally may ask "Remind you to sort purchases?" → **Turn on** / **Not now** ("Wally will remind you in the evening").
- It needs reminders on. There is no separate switch for it: to stop it, turn reminders off or keep the evening reminder earlier than your purchases.

### Budget alerts
- Set **per budget**, not in Settings: in the budget editor's **Limit** step, the switch **System notifications** (on by default).
- Alerts at **80%** ("Spending is close to a budget limit") and at **100%** ("A budget limit has been reached" / "A budget limit has been exceeded"), title "Budget update", at most once per threshold per budget period.
- System notifications come for purchases **imported in the background** (bank notifications / Apple Pay). While you use the app, the warning shows inside the app instead.

### Cannot do
- Send a weekly or monthly summary notification, or remind on certain weekdays only.
- Send reminders by e-mail.
- Notify one family member about another's spending (alerts are per phone).


---

## 9. Sound, Vibration, Appearance, Language, Main currency

- **Sound / Vibration** (Settings → General): switches, on by default, per phone. Wally plays short UI sounds and haptics on taps, saves, deletions, etc. On Android, sounds are silent when the phone is in Vibrate or Silent mode. On iPhone they follow the silent switch, since they play as ambient audio. If the app is silent, check the switch, the phone's silent/vibrate mode and the media volume.
- **Appearance**: menu with **Light**, **Dark**, **System** (follows the phone's dark mode). Per phone.
- **Language**: sheet with search ("Search..."). Pick a language and the app switches immediately. The names of built-in categories and wallets switch too; names you typed yourself stay as typed. Per phone: another phone on the same account can use another language.
- **Main currency**: sheet **Select Main Currency** (fiat and crypto lists). It is the currency Wally uses for totals that combine wallets (Home, History, budgets etc.); **each wallet keeps its own currency**, and records are not rewritten. Rates are downloaded automatically (refreshed when older than 12 hours) while there is internet. Under the General group: "Rates updated: …", or in red "Rates outdated: …" / "No rates available" (offline or never downloaded). On change, "Syncing rates" shows briefly. Failure: "Couldn't change the main currency. Try again." Main currency is per phone, not synced.
- **Troubleshooting**: totals show 0 or look wrong for a foreign-currency wallet → the rates are missing or outdated (red text under General). Connect to the internet and reopen Settings. Typed custom rates are covered in money.md (Currencies and exchange rates).


---

## 10. Category grid size and 12/24-hour time

- **Icons per row**: in the **category editor** (Settings → Data → Categories, or from the record sheet), tap the grid button in the header ("Icons per row: N") → choose **2, 3, 4 or 5 per row**. It applies to every category grid on this phone (default 3). Not synced, so a big phone and a small phone can differ.
- **12/24-hour clock**: no setting in Wally. Times follow the phone's clock format ("21:15" or "9:15 PM"). Change it in the phone's system date & time settings.


---

## 11. First run (onboarding)

The receipt-style setup asks one question per screen and prints each answer on a paper receipt. **Skip** is available on most steps; back goes to the previous question. Nothing except the terms and the statistics answer is saved until you tap **Open Wally** at the end.

Steps (some appear only depending on earlier answers):
1. **Are you new to Wally?** → **Yes, I'm new here** / **I already use Wally**. Text under it: "By continuing, you agree to our privacy policy and terms and conditions" (either answer accepts them).
2. *(I already use Wally)* **Let's bring your records back** / "They're kept in your Google Drive" → **Connect Google Drive**. Wally syncs and, if the Drive holds your data, opens Home with it (receipt: "Records: restored"). If the Drive is empty, the normal questions continue, with Drive already connected. On error or after 30 s: "Sync timed out. Please check your connection." / "Couldn't sync with Google Drive" with **Retry** or **Continue Without Sync**.
3. **What's your name?** (optional)
4. **Nice to meet you, <name>!** with the statistics question "Help improve Wally?" → **Allow** / **Don't allow** (required; changeable later in Settings → Legal).
5. **Who will keep the budget?** → Just me / The two of us / The whole family.
   - Two/family: **What's your partner's name?** / **What are their names?** (a profile per person), then **One Google Drive for everyone** / "Connect it on their phones too, and everyone picks themselves" → Connect Google Drive or Skip.
6. **Count in <currency>?** → **Yes, <currency>** / **Another currency** (main currency, guessed from the phone's region).
7. **Do you have several accounts?** ("A card, cash, savings…") → Just one / Several → **Which ones?** (e.g. debit card, cash, savings, credit card) → **How much is there now?** (starting balances).
8. **Where shall we start?** (pick several): See where the money goes / Don't overspend / Purchases recorded by themselves / Keep track of subscriptions. Each adds a step:
   - auto-record: **Which bank do you use?** (Android: bank notifications, then notification access; iPhone: the Apple Pay or bank-notification Shortcuts automation), and **Where should purchases go?** if there are several wallets;
   - categories: **Add a category of your own?** → Create a category;
   - limit: **How much a month for everything?** → a monthly budget;
   - subscriptions: **Which subscription shall we add?** (Netflix, Spotify, YouTube Premium, Disney+, iCloud+, Google One, Other…) → a repeating expense.
9. *(alone, Drive not yet connected)* **Keep a copy in Google Drive** / "Your records stay safe when you change phones".
10. **When shall we remind you to note expenses?** (or "…to sort purchases?" with a bank) → In the morning (09:00) / In the afternoon (14:00) / In the evening (21:00), or Skip. If notifications are refused: "Notifications are off. Allow them in Settings, or skip".
11. **Add your first expense** → Record an expense.
12. **All set, <name>!** / "You can change everything in Settings" → **Open Wally**. Failure to save: "Couldn't save your answers. Try again."

After onboarding, everything can be changed: wallets and balances (Wallets tab), currency, reminders and Drive (Settings), budgets, categories.

**Troubleshooting**
- *"I tapped I'm new but I have data on Drive"* → finish onboarding, then Settings → Shared budget → Connect with the same Google account. The onboarding data and the Drive data are merged.
- *"I want to redo onboarding"* → only through Settings → Delete all data & reset (or Delete account). This erases data, so export a backup first.


---

## 12. Tutorial hints

- After onboarding, Wally shows **short one-line hints** next to a button, over a dimmed screen, **one at a time**, with about 40 seconds of app use between them. About 30 hints in total, e.g. "Tap to keep a copy of your data in your Google Drive", "Tap to set up reminders", "Tap to change your main currency", "Tap to create your own categories", "Tap to choose how many categories go in a row", "Tap to set the time, if it wasn't just now".
- Tapping the highlighted element uses it and closes the hint. Tapping elsewhere or Back just closes it. Each hint is shown **once per install**. A hint never appears for a feature you have already used. Some wait until they make sense (e.g. the wallet switch only with 2+ wallets). Some hints are phone-specific (Android vs iPhone).
- **Cannot do**: replay or reset the hints. There is no setting; they come back only after a full wipe (Delete all data & reset / reinstall). There is also no option to turn hints off, but each one is dismissed with a single tap and never comes back.


---

## 13. Statistics consent, rating, friend invite, updates

- **Usage statistics and crash reports** (Settings → Legal): off until you agree. Asked once in onboarding (or once on Home for older installs and restored backups): "Help improve Wally?" Data goes to the developer through Google Firebase. Records, exact amounts, names and anything typed stay on the phone. Turn it off any time; it takes effect immediately.
- **Rate Wally** (Settings → Support): opens the App Store / Google Play page. Separately, the store's own rating prompt may appear after a save (from the 2nd day of use, the next day, then about weekly). The store decides whether it actually shows, and it never shows to someone who already rated. Wally has no rating dialog of its own.
- **Friend invite**: on about the 7th day of use, after saving a record: "Recommend Wally to friends?" → **Share** (system share sheet with a link to https://www.watch-my-wallet.com/go) / **Not now** (asked once more a month later, then never).
- **Update available**: a dialog may announce a new version → **Update** / **Later**.
- **Support contact**: Settings → Support → **Help & Feedback** (e-mail support@watch-my-wallet.com). There is no in-app chat.


---

## 14. Home-screen widgets, shortcuts, Siri

- **Home-screen widgets: none** on Android or iPhone (no widget in the app as of this version).
- **Android app shortcut**: long-press the Wally icon → **Add record** (opens a new record). It can be dragged to the home screen as a shortcut.
- **iPhone quick action**: long-press the Wally icon → **Add Record**.
- **iPhone Shortcuts / Siri / Action button** (iOS 16+):
  - **Open New Record**: opens Wally on a new record. It can be put on the Action button or Back Tap. Siri phrases include "Add a record in Wally", "New expense in Wally", "Log spending in Wally", "Add expense in Wally", "New record in Wally". It **opens** the record sheet; the amount is not dictated through Siri.
  - **Log Card Payment** (Amount, Merchant, Card) and **Log Bank Notification** (Text, App, Title, Bank): for Shortcuts **automations** that record Apple Pay payments or bank notifications without opening the app (imports.md).
- **Cannot do**: a balance or budget widget; Siri/Google Assistant voice entry of an amount ("Hey Siri, I spent 5 on coffee"); Apple Watch or Wear OS app.


---

