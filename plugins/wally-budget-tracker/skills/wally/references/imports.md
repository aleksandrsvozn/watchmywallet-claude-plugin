# Automatic import of purchases

Bank notifications on Android and on iPhone with iOS 27, Apple Pay on earlier iPhones, sorting imported purchases, shops and services.


## 1.0 The big picture

Wally has no bank login and no open banking. It records purchases from what the phone itself sees:

| Phone | How purchases arrive | Needs |
|---|---|---|
| Android (7.0+) | Wally reads the notifications ("pushes") of the banking apps you connect | Notification access for Wally |
| iPhone on iOS 27 or newer | A Shortcuts automation, "When I receive a notification from [bank app]", passes each bank notification to Wally's action **Log Bank Notification** | A one-time Shortcuts setup |
| iPhone on iOS 16 to 26 | A Shortcuts "Wallet" (or "Transaction") automation passes each Apple Pay payment to Wally's action **Log Card Payment** | A one-time Shortcuts setup |

Everything runs on the phone. The notification text is never sent to a server, and categories are picked on the phone from a built-in list of shops and from your own past choices (no AI).

Only **new** purchases are recorded, from the moment you connect. Older bank history can't be imported this way. (On Android, notifications still showing in the notification shade when you connect are read once. See 1.1.)


---

## 1.1 Android: connecting a bank

**Where to start (any of these):**
- **Settings → Data → Banks**: a sheet that lists every bank. Tap **Add bank**.
- **Wallets** tab → tap a wallet card → **Manage** → **Bank sync**: the sheet "Banks of “[wallet]”". **Add bank** connects straight into that wallet and skips the wallet step.
- The wallet editor's **Connect a bank** button.
- During onboarding: "Which bank do you use?"
- "Shops and services" with nothing in it shows **Connect a bank** when no bank is connected on any phone.

**Steps (title "Connect a bank"):**
1. **Trust screen.** Four points: "Only your bank's notifications", "Stays on your phone", "Smart categories", "You stay in control". **How it works** explains the rest. Tap **Continue**.
2. **Allow access to notifications.** Tap **Open settings** and switch Wally on in the phone's notification-access list. When you come back the flow moves on by itself. It skips this step if access is already on. The screen also says: "On Xiaomi, Huawei or Samsung, also allow Wally to run in the background — otherwise the system may stop the import."
3. **Choose your bank.** "Pick one or several banks — they all go into one wallet."
   - The list opens on your country, which Wally guesses from the SIM, then the network, then the phone's language. Change it with **Country**.
   - Order: banking apps installed on this phone first (any country), then your country's banks, then international apps (Revolut, Wise, N26 and others).
   - **Detected on this phone**: other apps whose notifications showed an amount with a currency.
   - Search covers every country's banks ("In other countries").
   - A bank this phone already records shows as **Connected** and can't be picked again.
   - Bank not listed? Tap **Other app** ("Your bank isn't listed? Pick its app") and choose any app on the phone from **Choose an app**.
   - Picking a mail, SMS or chat app (Gmail, WhatsApp, Telegram, Messages…) brings up a warning first: "It's an app for messages or mail: any message with an amount, like “50 €”, would become an expense. Connect it only if your bank sends its notifications there." The buttons are **Connect anyway** or back out. Such apps never appear under "Detected".
4. **Wallet for [bank].** Choose **New wallet “[bank name]”** (the default) or **Or add to an existing wallet**, then tap **Connect**.
   - A new wallet takes the bank's currency when the catalog knows it (Swedbank Latvija: EUR). Multi-currency apps like Revolut get your main currency.
   - If this bank was recorded on another phone before (an old phone, or Wally before a reinstall), Wally pre-selects the wallet it fed there, so the history continues in the same wallet.
5. The toast "Bank connected" (or "Banks connected") says "New purchases will appear automatically".
6. If your daily reminders are off, Wally then asks "Remind you to sort purchases?" (see 1.9).

**Catalog size:** 632 banking apps in 104 countries, plus "Other app" for anything else.

**How banks are read:** every bank, from the catalog or picked as "Other app", is read by the same general recognizer, which understands amounts, currencies, merchants and income words in many languages. Don't promise that a particular bank is "fully supported": if its notification shows an amount with a currency, Wally can usually read it.

**After connecting:** notifications of that app still showing in the notification shade are read once right away. Ones already recorded are skipped.


---

## 1.2 Android: what Wally reads in a notification

**What becomes a record:**
- **The amount:** the first amount with a currency that isn't a balance ("Available balance…", "Avl bal" and similar in many languages are skipped).
- **The currency:** an ISO code next to the amount (EUR, USD…). Otherwise the sign, read as the bank's own currency when it can mean that ("$" from a Mexican bank is pesos), else as the wallet's currency, else as the sign's usual currency.
- **Expense or income:**
  - An explicit "+" or "−" sign decides.
  - Otherwise words decide: "received", "refund", "credited" and their equivalents in many languages mean income.
  - **With nothing to go by, it's an expense.** Spending is far more common.
- **The shop:** the text after "at", "pie", "@", "в Rimi" and similar, or the notification title when apps put the shop on top ("Wolt" over "Paid €27.13 at Wolt"). When unsure, Wally names no shop at all, because a wrong shop would teach a wrong rule.
- **The comment:** the record's comment is the whole notification text, title and body, up to 1000 characters. You can add your own note after it in the record sheet.
- **Date and time:** when the notification was posted.

**Skipped on purpose (not recorded):**
- One-time codes, PINs, 3-D Secure "confirm this payment" requests.
- Declined payments and payments that are only upcoming or requested.
- Balance-only notifications, ads and anything without an amount and a currency.
- Notifications of apps that aren't connected. They are only checked for "Detected on this phone", and their text is not stored.

**The "Added" notification and Undo:** after each import Android shows "Added: −12,50 € · Rimi → Food".
- Tap it to open the record.
- **Undo** deletes the record, the same as deleting it in the app, and the notification changes to "Undone".
- Several imports group under "Added N transactions".
- These notifications appear only if Wally may post notifications. Without that permission, imports still happen, silently.

**Budgets:** budget alerts are checked again after every import.

**Moving money between your own wallets:** if one connected wallet gets "−50 €" and another gets "+50 €" (same amount and currency, opposite directions, within 2 days), Wally joins them into one **Transfer** instead of an expense plus an income. It only does this when the match is unambiguous.


---

## 1.3 "This is income" / "This is an expense": a rule per notification wording

If Wally got the direction wrong (it recorded a refund or an incoming transfer as an expense), there are two ways to fix it:
- **In the record sheet:** change the record's type. Wally asks "This entry is now income in “[category]”. And new notifications like it?" (or "…an expense…"). Answer yes, and future notifications with **the same wording** get that type and category.
- **On the Sort purchases screen:** tap **This is income** / **This is an expense** on the card, then pick a category. The line under the card reads "Type and category go on this payment and on new notifications like it".

How "the same wording" is matched:
- Numbers are ignored, so a different amount, date or reference number still matches.
- The rest of the text, title included, must be the same, ignoring letter case.
- The rule applies on every phone (it syncs).
- It's only available for bank-notification records. Apple Pay passes no text, so its records have nothing to learn from.

On iPhone, an automation made before the guide's "Title" page passes no title. Its notifications get a different key than the same notification on Android, so a rule taught on one may not apply on the other. Nothing breaks; the push just goes by the normal recognition.


---

## 1.4 Duplicates: what Wally does about double records

Wally checks for repeats before saving:
- **The same notification delivered again** (the bank updates it, the phone reboots, Wally is reinstalled on Android) is recorded once.
- **"Pending" then "booked"** from one bank, the same shop within 10 minutes, counts as one purchase.
- **A bank notification and an Apple Pay payment** of the same purchase within 15 minutes count as one.
- **Apple Pay firing twice** for one tap within the same minute is one payment.
- **Two Android phones of one person** that both get the bank's notification record it once after they have synced. A bank moves to the phone whose notification arrived last (see 1.6).
- **A record you deleted** doesn't come back when the same notification is delivered again.

Known limits:
- **Two equal purchases** at the same shop within that 10-minute window may be recorded **once** (the second is taken for a repeat).
- **iPhone, iOS 27:** connecting bank notifications while Apple Pay is also connected asks "Disable Apple Pay?" ("Apple Pay payments will now also come as your bank's notifications and would be recorded twice."). **Disable** removes Apple Pay from this iPhone, and the guide then starts with "First delete the old Apple Pay automation in Shortcuts". **Keep** leaves both on. Keeping both may record a purchase twice when the bank's notification and the Apple Pay payment are more than 15 minutes apart.
- **Two Android phones before they sync** after a bank moved: a notification both phones get in that gap may be recorded twice.


---

## 1.5 Wallet per bank, several banks, the bank screen

- Each connected bank records into **one wallet**. One wallet can hold **several banks** (pick them together, or use **Add bank** from that wallet's **Bank sync**).
- No record remembers which of a wallet's banks it came from, so a wallet's count of imported purchases stands for each of its banks.

**The "Banks" sheet** (Settings → Data → Banks, or a wallet's Bank sync) shows each bank with a status:
- **Recording**: works on this phone.
- **No access**: Android notification access was turned off.
- **On another phone**: another of your devices records this bank now.

**The bank's screen** (tap a bank):
- Its wallet, "This month" (N purchases · sum), "Last purchase …" and "This phone · Notifications" / "Another phone".
- "Shops and services · N" with **All**.
- On iPhone, **Setup guide** reopens the Shortcuts guide.
- **Disconnect bank** asks "Disconnect [bank]?": "The wallet and its records stay in the app, but new transactions will no longer be imported."

A disconnection is permanent for that connection. To record the bank again, connect it again; that creates a new connection. Deleting a wallet also disconnects its banks.

**Lost notification access (Android):** Home shows "Bank import stopped — no access to notifications. Tap to allow." The bank screen shows "No access to notifications" with **Grant access**.


---

## 1.6 Moving bank setup between phones

Banks connected on one phone sync to your other devices through Google Drive, but **each bank records on one device**.

**Android to Android** (a new phone, or the same phone after a reinstall):
1. Sign in to the same Google account and let the data sync.
2. Connect the bank on the new phone. The wallet step pre-selects the wallet the old phone used.
3. The **first notification of that bank on the new phone** (any notification, even an ad or a code) moves the bank there for good.

Until that first notification, the old phone keeps recording, so nothing is lost if the new phone isn't ready yet. The old phone then shows a card on Home, "[Bank] purchases are now recorded by another device"; **✕** hides it.

**iPhone:** each iPhone's banks and its Apple Pay are its own and never move. On a new iPhone, set up the Shortcuts automation again. Its first notification from a bank's app connects that bank on this iPhone. The wallet is this iPhone's chosen notifications wallet, else the wallet the bank fed on another device, else the default wallet.

**Two people, one bank:** a husband's Revolut on Android and a wife's Revolut on an iPhone stay two separate connections, each recording into its own wallet.

**Exception:** mail, SMS and chat apps connected as a bank stay connected on every phone they were connected on. They don't move.

Known limit: two people who share one Google account and the same bank on two Android phones will move the bank back and forth.


---

## 1.7 After a phone reboot (Android)

- Android restarts Wally's notification reader by itself after a reboot. No action needed.
- When the reader starts again, it reads the bank notifications still showing in the notification shade, so purchases notified while it was down are caught up, as long as the notifications weren't swiped away. One already recorded is skipped.
- If the system or a firmware battery saver stops the reader, Wally asks Android to start it again.
- On Xiaomi, Huawei and Samsung, allow Wally to run in the background, otherwise the system may stop the import.
- A notification dismissed before the reader saw it can't be recovered. Add that purchase by hand.


---

## 1.8 iPhone: bank notifications (iOS 27 or newer)

**Where:** the same entry points as Android (Settings → Data → Banks → Add bank, a wallet's Bank sync, onboarding). You don't pick a bank: the automation tells Wally which app each notification came from.

**Steps in Wally:**
1. **Trust screen**, then **Continue**.
2. **The wallet** for all your banks' purchases. The default is a new wallet, "Bank cards", in your main currency. Opened from a wallet's Bank sync, that wallet is used.
3. If Apple Pay was connected on this iPhone: **Disable Apple Pay?** (see 1.4).
4. **Set up Shortcuts**, a picture guide with **Open Shortcuts** and **Done**.

**The Shortcuts steps** (English iOS labels):
1. Open Shortcuts, tap "+" at the bottom, then "Automation" in the panel that opens.
2. Find "Notification" in the list and choose it.
3. Tap "App": here you pick the apps whose notifications start the automation.
4. Find your bank's app and choose it, e.g. Revolut. (Optional: **Add another bank**, then "+" next to it, for each bank you pay with. One automation covers all banks.)
5. Tap "Search" at the bottom, type "Log Bank Notification" and tap Wally's action.
6. Tap the "Text" field, then "Select Variable" above the keyboard.
7. Choose the blue "Notification" under the card with your banks.
8. "Text" now shows the blue "Notification". Tap it and choose "Body".
9. Fill "App" the same way: Select Variable → Notification, then tap the blue "Notification" and choose "App".
10. Fill "Title" the same way, choosing "Title".
11. Tap "‹" at the top left to save. The next purchase your bank notifies you about appears in Wally, even while the app is closed.

**What gets recorded:**
- The same recognition as Android, reading the title and text together.
- The time is the moment the automation ran; iOS doesn't pass the notification's time.
- The first notification from an app connects that app as a bank on this iPhone, even if it's an ad. Ads and codes are then skipped.
- The iPhone shows Wally's answer as a Shortcuts banner: "Added: …" on success. An ad or a repeat ends silently.

**Messages the automation can show, and what to do:**

| Message | Cause | Fix |
|---|---|---|
| "In the Wally action, fill the “App” field: tap it → “Select Variable” → “Notification”, then tap the blue “Notification” in that field and choose “App” in the list" | The App field is empty, or holds the notification text instead of the app name | Fix the App field as described |
| "In the Wally action, set the “Text” field to the “Body” variable" | No text and no title reached Wally | Set Text to Notification → Body |
| "[Bank] is connected on another device. To record its purchases here, fill the “App” field…" | An older (3.1) automation without App, and the bank records on another device | Fill App as described |
| "Not added: no [currency] exchange rate yet — open Wally online, then add the payment by hand" | The purchase is in another currency than the wallet, and no rate is stored yet | Open Wally online once, then add this one by hand |
| "Couldn't add the payment — please add it in Wally by hand" | Something failed, or no wallet exists | Add it by hand; check a wallet exists |

**Good to know:**
- "Shortcuts may now and then miss a notification — add such a purchase by hand."
- There is no Undo banner on iPhone. Delete a wrong record in History.
- Disconnecting a bank in Wally stops it. A push from that app won't connect it again until you run the connect flow again on this iPhone.


---

## 1.9 iPhone: Apple Pay (iOS 16 to 26)

**Who gets it:** iPhones before iOS 27. On those, the connect flow shows "Bank notifications" greyed out ("Needs iOS 27, you have iOS X") and Apple Pay selected. On iOS 27 and newer, new connections use bank notifications instead. An Apple Pay connection made before still works, and **Setup guide** on its bank screen shows the text guide for iOS 27.

**Steps in Wally:** Trust screen → **Continue** → wallet for Apple Pay → **Set up Shortcuts** guide → **Done**.

**The Shortcuts steps** (iOS 26 labels; iOS 18 and earlier in brackets):
1. Open Shortcuts, go to the Automation tab, tap + ("New Automation" when the list is empty) and choose "Wallet" ("Transaction").
2. Tick the cards you pay with, pick "Run Immediately" and tap "Next".
3. Tap "Create New Shortcut" ("New Blank Automation"), type "Log Card Payment" in "Search Actions" and tap Wally's action.
4. Tap the empty Amount field, then "Select Variable".
5. Tap the blue "Shortcut Input" at the very top.
6. Tap the inserted "Shortcut Input" in Amount and choose "Amount".
7. Merchant the same way: choose "Merchant".
8. Card the same way: choose "Card or Pass".
9. Check that Amount, Merchant and Card show "Amount", "Merchant" and "Card or Pass", then tap ✓.

**iOS 27 text guide** (an existing Apple Pay connection):
1. Create a new shortcut, Edit → Automation → "Wallet", and select your cards.
2. Add "Log Card Payment".
3. Fill Amount, Merchant and Card as above.
4. In the shortcut's info → Privacy, turn on "Allow Running When Locked", because you usually pay with the iPhone locked.
5. Tap Done.

**What is passed:**
- Only the amount, the merchant and the card name. Wally never sees the card number or bank account.
- The card name is used only to tell payments apart; it isn't shown.
- Every Apple Pay payment is recorded as an **expense**. Refunds aren't recognized.
- The time is when the automation ran.
- With no currency in the amount, Wally assumes the iPhone region's currency, then the wallet's.

**Limits:**
- Only contactless Apple Pay payments at a terminal.
- **Declined payments:** Shortcuts runs the automation on a declined payment too, and it is recorded. Delete such a record by hand.
- One Apple Pay connection per iPhone. Connecting again replaces it.

**Messages and fixes:**

| Message | Meaning or fix |
|---|---|
| "Added: [amount] · [merchant]" | Success |
| "Already in Wally — not added twice" | A repeat; nothing to do |
| "Not added: Shortcuts didn't pass the amount or merchant" | Amount or Merchant isn't set to the variables, or Shortcuts glitched (an empty or zero amount). Check steps 4–8 |
| "Not added: couldn't read the amount “…” — please add it in Wally by hand" | Add that payment by hand |
| "Not added: no [currency] exchange rate yet — open Wally online, then add the payment by hand" | Open Wally online once, then add it by hand |
| "Connect Apple Pay in Wally first" | No Apple Pay connection on this iPhone, or its wallet was deleted. Reconnect in Wally |


---

## 1.10 Sorting imported purchases

**How a category is chosen at import**, in order:
1. A "This is income / expense" rule for that notification wording, if it has a category.
2. **Your rule for the merchant**, taught by your earlier choices. It beats the built-in list. A rule into one of your own transfer categories (an ATM into "Cash") turns the outgoing purchase into a transfer to that wallet.
3. **The built-in list of shops and brands** (several thousand, by country).
4. Otherwise **Uncategorized**.

Nothing leaves the phone, and there is no AI in this.

**Where to sort:**
- **Home** shows the card "N purchases without a category". **Sort** opens the screen; **Hide the card** hides it until a new uncategorized purchase arrives.
- The same card appears at the top of "Shops and services".
- The evening reminder (below) opens it too.

**The "Sort purchases" screen** (full screen, "2 of 5" progress):
- **One card per merchant**, with its purchases listed and the total.
  - Pick a category and **all checked purchases** go there.
  - The merchant also learns the rule: "The category goes on all N purchases and on new purchases at [merchant]".
- **Tap a purchase** to uncheck it ("for later"). The ones set aside come back on a last card. There the pick files only those, and the merchant's future purchases keep their rule ("Only these N purchases: new purchases at X stay in “Y”").
- A purchase **without a recognized shop** gets a card of its own: "The category goes on this purchase".
- **This is income / This is an expense** flips the card's type (see 1.3).
- After the categories, your own **transfer categories** are offered for purchases ("Cash" moves an ATM withdrawal into the cash wallet).
- **Skip** moves to the next card. **Undo** reverts the last pick, its rule included.
- When done: "Sorted N purchases". A pick that pushes a budget over a threshold shows the budget warning.

**Changing an imported record's category in the record sheet** asks "This purchase is now in “X”. And new purchases at [merchant]?":
- **This and new ones** teaches the rule.
- **Only this one** leaves the rule as it was.

If more of that merchant's purchases wait without a category, it then asks "N more purchases at [merchant] have no category. Put them in “X” too?" **Yes** / **No**.

**The evening reminder:**
- If reminders are on, the day's **last** reminder becomes "Sort your purchases?" ("N purchases came in today without a category. Takes a couple of minutes") whenever purchases came in without a category since the previous evening's reminder. Tapping it opens Sort purchases.
- With no such purchases, it's the usual reminder.
- After connecting a bank with reminders off, Wally asks "Remind you to sort purchases?" (**Turn on** / **Not now**).
- Times are set in Settings → Notifications. The caption there: "If purchases came in without a category, the day's last reminder will ask you to sort them".
- On iPhone the count is prepared when the app schedules reminders, so it may lag behind the latest purchases.


---

## 1.11 Shops and services (merchant rules)

**Where:** Settings → Data → **Banks** → tap a bank → its "Shops and services · N" list. **All** opens the full **Shops and services** screen for every bank.

What's there:
- "Tap a merchant to see its payments or choose where its new purchases go."
- Sections per bank, and **Search merchant**.
- Each merchant shows its number of payments and a plaque with where its **new** purchases go:
  - a category, by your rule or by the built-in list;
  - "hidden" when the category is hidden;
  - a dashed plaque when the rule can't apply, or when new purchases come in without a category.
- A disconnected bank's section is marked "disconnected".

**Tap a merchant** for a menu:
- **Payments** opens History filtered to that merchant.
- **Change category**: "Where should new purchases at X go? Past payments stay as they are." The toast says "New purchases at X will go to “Y”".
- **Remove rule** (while there is one): new purchases go by the built-in list again, or come in without a category.

Rules apply on every phone (they sync). Changing a rule never changes past payments.

Empty screen: "Shops and services where you pay by card will appear here".


---

## 1.12 Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| Android: nothing imports at all | Notification access off (Home banner "Bank import stopped…"), or the system killed Wally in the background | Tap the banner, or the bank screen's **Grant access**. On Xiaomi/Huawei/Samsung allow background running / no battery restriction |
| Android: one bank imports, another doesn't | That bank isn't connected on this phone, or shows **On another phone** | Connect it here (Settings → Data → Banks → Add bank). Its first notification here moves it |
| A purchase is missing | The bank sent no notification, or the notification was a code, balance, ad or declined, or had no amount with a currency. Or it was swiped away while the reader was down. Or an equal purchase at the same shop came within 10 minutes. Or there's no exchange rate yet for a foreign-currency purchase. Or Shortcuts missed it (iPhone) | Add it by hand. Check the bank's app notifications are on |
| Imported as an expense but it's income (or the reverse) | No sign or known word told the direction; the default is an expense | Change the type in the record sheet and answer yes to "And new notifications like it?", or use **This is income** in Sort purchases |
| Wrong amount | The record is in the wallet's currency, converted at stored rates (the original amount is kept). Or the notification had several amounts, a fee or card digits next to a currency sign | Edit the record. Check the wallet's currency is right |
| Wrong currency | The bank writes only "$" or "kr"; Wally assumes the bank's or the wallet's currency | Edit the record. Put the bank in a wallet of its currency |
| Wrong category | The built-in list or your rule filed it | Change it in the record sheet → **This and new ones**, or in Shops and services → **Change category** |
| Wrong or no shop name | Wally names no shop when unsure | The full notification is in the comment. Sort it by hand |
| Recorded twice | Apple Pay plus bank notifications on one iPhone, or two Android phones before they synced | Delete the extra. On iPhone 27, disable Apple Pay in Wally and delete its automation |
| Bank not in the list (Android) | Not in the catalog | **Other app** → pick its app. It's read by the general recognizer |
| Bank not in the list (iPhone 27) | No list needed | Pick the bank's app in the Shortcuts automation (step 4) |
| Apple Pay declined payment recorded | Shortcuts runs on declines too | Delete it by hand |
| Many "Uncategorized" | Shops not in the built-in list | Sort them once: the merchant remembers |

---

## 1.13 Cannot do (imports)

- No bank login, open banking or bank API. Wally never connects to bank accounts and never moves money.
- No import of past bank history from notifications. Only new purchases are imported (plus, on Android, notifications still in the shade at connect time).
- No card or bank statement import from the bank (PDF or CSV statements). Wally's own Import reads only Wally backups and tables in Wally's own export layout (data-and-settings.md, Import).
- No SMS reading as such. An SMS app can be connected via **Other app**, with the chat-app warning.
- iPhone before iOS 27: no bank notifications; only contactless Apple Pay.
- iPhone: no automatic setup. The Shortcuts automation must be made by hand, and Wally can't change an existing automation.
- Apple Pay: no refunds, no online or in-app purchases (only payments at a terminal), and declined payments aren't filtered.
- No undo button on iPhone imports. Android's Undo is in the "Added" notification.
- A record doesn't show which of a wallet's banks it came from.
- Shortcuts or a killed reader may miss a notification. Wally can't detect that.

---

