# Budgets, recurring records, wallets, categories, debts, transfers, currencies, profiles

Area: budgets, recurring records, wallets, categories, debts, transfers, currencies and exchange rates, profiles.
UI labels in quotes are the exact English UI texts.

Bottom navigation tabs: "Home", "History", (the big "+" = "Add record"), "Wallets", "Settings".
The "Wallets" tab has three segments at the top: "Balance", "Budget", "Debts".

---

## 1. Budgets

### What it does
A budget is a spending limit for a period. Wally adds up the expenses that fall into it and shows what is left, what is over, and how many days remain. Budgets count **expenses only** (never income, never transfers).

### Where
"Wallets" tab → "Budget" segment. Empty state says "Plan your spending" / "Set a limit and keep track of what remains".

### How to create one
1. "Wallets" → "Budget" → "New budget" (the add tile at the end of the list).
2. The editor ("New budget") has four steps, walked with "Next":
   - **Category**: "Budget for all spending" or one expense category. A main category with subcategories opens them; you can pick the whole main category (its own tile first) or a single subcategory. Debt categories can have budgets too.
   - **Limit** ("Limit"): the amount, must be greater than 0 ("Enter an amount greater than zero"). Up to 15 characters.
   - **Wallet**: "All wallets" or one wallet.
   - **Period** ("Period"): "Every week", "Every month", "Every year" or "Custom"; a "Start" date; an "End" date or "No end date". "Custom" needs an end date.
   - Switch "System notifications" (on by default).
3. "Create budget". A toast "Budget created" appears; if the budget is already at 80 %/100 % at creation, a warning is shown instead.

Defaults: start = the first day of the current month, period = month, all spending, all wallets, currency = your main currency.

### Currency of a budget
- "All wallets": the budget is in your main currency (as it was when the budget was created/edited).
- One wallet: the budget is in that wallet's currency. Switching the wallet in the editor converts the typed limit at the current rate; if there is no rate the editor shows "This amount couldn't be converted. Check the exchange rate."
- Expenses in other currencies are converted into the budget's currency at the current rate. An expense with no rate is left out and the card says "Some spending couldn't be converted".

### How periods work
- **Week** = Monday to Sunday (always; there is no setting for the first day of the week).
- **Month** = calendar month (1st to last day). **Year** = calendar year.
- The start date only trims the first period: a monthly budget starting on the 15th counts the 15th to the end of that month first, then full calendar months. Periods cannot start on a custom day such as payday (use "Custom" for a one-off date range).
- "Custom" = one fixed range from start to end, no repeating.
- With an end date, the budget stops after it and moves to the "Completed" section (collapsible), showing its last period.
- Statuses: running; upcoming ("Starts <date>", counts nothing yet); "Completed"; "Needs attention" (its wallet or category was deleted; it counts nothing until edited).

### What counts
- Every expense in the period, of the chosen category (the main category includes all its subcategories) and wallet.
- Expenses of **all profiles** count. Budgets belong to the whole account, not to a profile.
- Records of a debt with "Count as expense" switched off do not count.
- Future-dated expenses count once their date is inside the period.

### The budget list and colours
- Each card shows what is spent of the limit ("X of Y"), "Remaining X" or "Exceeded by X", days left ("last day" on the final day), a progress bar.
- Colours run on one scale from dark green through yellow to red as the budget fills.
- **Subcategory budgets inside the main one**: a budget for a subcategory is drawn as a part of its main category's budget card when both have the same wallet and period type and the subcategory limits fit inside the main limit. Otherwise it is shown as a separate row inside the card or as a separate card. The editor says where it will go ("Will sit inside the X budget", "Doesn't fit in X: Y free — will be a separate card", "Will sit inside X as a separate row: it has a different period", "...: it has a different wallet"). What the main category spent beyond its subcategory budgets shows as "Other".
- **Reorder**: long-press a card and drag. The order is kept on this phone only. Completed budgets cannot be moved. Before any drag, budgets are sorted: needs attention, upcoming, running, newest first.

### Budget details
Tap a budget card → a screen with the budget's ring and the expenses it counted in the **current period only**, grouped by day ("No expenses in this period yet"). Records can be opened, edited and deleted there. The pencil in the top bar opens "Edit budget".

### Alerts (warnings and notifications)
- Two fixed thresholds: **80 %** ("Spending is close to a budget limit" / "X is close to its limit") and **100 %** ("A budget limit has been reached" / "Limit reached: X"; past it: "A budget limit has been exceeded" / "Limit exceeded: X"). The thresholds cannot be changed.
- Each threshold fires at most once per budget per period.
- A record you save yourself in the app gives an in-app toast, not a system notification.
- A **system notification** ("Budget update") comes only for spending the app adds by itself: imported bank/Apple Pay purchases and recurring payments (for a recurring payment, only if it is dated today). It needs the budget's "System notifications" switch on and notification permission for Wally ("Notifications are disabled in device settings" otherwise). Tapping it opens the budget.
- While typing a record, the record sheet shows plaques with the budgets the record would move (and how much would be left).
- Category tiles in the record sheet can carry a pill with the % left of that category's budget ("35%", "0%", "−15%").

### Edit and delete
"Edit budget" (pencil on budget details, or the editor) → change any step → "Save changes" ("Budget updated"). Delete in the editor → "Delete this budget?" / "The budget "X" will be deleted. Your records stay as they are." Only the budget is removed; no records are touched.

### Limits and edge cases
- No limit on the number of budgets found in the code.
- A second budget with the same category, wallet and period type overlapping in dates is refused: "A matching budget already exists" with "Open existing budget".
- A budget whose wallet/category/profile was deleted on another phone while the editor was open: "This budget's wallet was deleted. Choose another one" (same for category).
- Budgets sync between phones on the same Google account. Their order is per phone.
- Budgets can also be created/changed from the ChatGPT/Claude connector (other area).

### Cannot do
- No rollover/carry-over of unspent budget to the next period. (Home has a separate "Balance carry-over" option for the Home balance, not for budgets.)
- No budgets for income, savings goals or transfers.
- No budget for several chosen categories at once (one category or all spending), and no budget for a few chosen wallets (one wallet or all).
- No per-profile budget (all profiles' spending counts).
- No custom start day for monthly periods (payday), no custom week start.
- No history of past periods of a repeating budget (details show the current period only; finished fixed-date budgets show their last period under "Completed").
- No adjustable alert thresholds (only 80 % and 100 %), no daily spending allowance.
- No sharing a budget with someone on a different Google account.


---

## 2. Recurring records ("Repeatable records")

### What it does
A record (expense or income) or a transfer that repeats on a schedule, like rent or a subscription. Wally adds each payment as a normal record on its day.

### Where
- Create: in the record sheet ("Add record"), tap the date button → toggle "Single Date" / "Repeatable" → "Repeatable".
- Manage: "Settings" → "Data" group → "Repeatable records" (a list of all repeats; empty: "No repeatable records" / "Create repeatable records to manage them here").
- From History: a payment of a repeat shows "Upcoming payments are changed in "Repeatable records"" under its date; a planned (grey) payment in History has "Edit repeat".

### How to create
1. Open the record sheet, enter amount, category, wallet.
2. Tap the date → "Repeatable".
3. Fill the form:
   - "Name" (required for records, e.g. "Rent, Gym"; a transfer repeat has no name, its category names it).
   - "How often": "Every day", "Every week", "Every month", "Every year" or "Custom" (Custom = every N days/weeks/months/years, N from 1 to 99).
   - Weekly: "On which days" (one or several weekdays).
   - Monthly: "On which day": a day number (day 29–31 falls on the last day in shorter months: "(or the last day of the month)") or "on the first/second/third/fourth/last <weekday>".
   - Yearly: a month and a day.
   - "Start" date, "End" date or "No end", and "Time".
4. "Save", then save the record.
Transfers can repeat too (pick a transfer category, then Repeatable).

### When payments are added
- There is **no background job**. Payments are created when the app starts, when it comes back to the foreground, after you save a record, and after a sync. If the phone is not opened for a week, the missed payments are all added the next time the app is opened, each with its own date.
- Payments are created up to **today** only. A start date in the past back-fills every payment from the start date to today.
- Future payments appear in History as grey "planned" entries ("Upcoming payments of your repeats, in grey and not counted in totals"), up to 366 days ahead. They are not counted in History totals until their day comes.
- Each payment is a copy of the repeat's template (amount, category, wallet, comment, profile) at the repeat's time of day.
- A recurring transfer needs an exchange rate if the wallets have different currencies; without one, that day's transfer waits until a rate is available.

### Editing
- Tap the repeat in "Repeatable records" → the form/sheet opens on its template → change → save ("Repeat updated").
- An edit changes **upcoming** payments only. Payments already made up to today stay as they were.
- Editing one single payment (in History) changes only that record, not the repeat.

### Stopping / deleting
- To end a repeat: set an "End" date, or delete it.
- Delete in the repeat form → "Delete Repeatable Rule?" ("It will stop creating repeatable records, and this action can't be undone.") → then "Delete all records?" with "Keep records" (past payments stay) or "Remove records" (all payments the repeat made are deleted). The cross keeps the repeat.
- A repeat shows "Stopped" (and makes no payments) when its wallet is deleted, its amount is 0 or invalid, or it has no remaining payments of its own. It is not deleted; it restarts if the wallet comes back (e.g. by sync).
- If the repeat's category is deleted, new payments go to "Uncategorized". If its profile is deleted, they go to the active profile.
- A repeat that pays a debt stops by itself once the debt is paid off, or when the debt is deleted.
- To skip one payment (this month's rent, say), delete that payment: from version 3.6 the repeat goes on and makes the next one on its day, and the deleted one doesn't come back, on other phones either. In version 3.5 and earlier, a deleted **most recent** payment of a repeat that is still running comes back the next time the app adds repeats; updating Wally fixes it. To stop payments, set an **End** date or delete the repeat in **Settings** → **Repeatable records**.

### Limits
- Interval 1–99 in the form.
- No limit on the number of repeats found.

### Cannot do
- No reminder/notification before a recurring payment is due (only budget alerts if one is crossed).
- No payments added while the app stays closed; they appear on next opening.
- No "skip this one payment" action (see above).
- No variable amounts per occurrence (each copy has the template amount; edit single records afterwards).
- No automatic detection of subscriptions.


---

## 3. Wallets

### What it does
A wallet is a place money is kept: cash, a card, a bank account, savings, crypto. Every expense, income and transfer belongs to a wallet. A wallet's balance is the sum of its records.

### Where
"Wallets" tab → "Balance" segment: wallet cards two per row, "Total balance" at the top, "New wallet" at the end. Also "My Wallets" sheet from the record sheet's wallet key.

### Create
"New wallet" → "Create Wallet", steps:
1. "Details": "Name" (required, with suggestions like Cash, Savings, Revolut…), "Additional info" (optional, e.g. "Personal, Joint").
2. "Currency": pick a currency (fiat or crypto) and "Initial Balance".
3. "Icon": 20 wallet icons.
4. "Color": 70 colours (14 tones × 5 shades).
Then create ("Wallet added").
- The initial balance is saved as an income record in the category "Initial balance" (visible in History and editable/deletable there as a record). Only a positive amount can be entered; a negative starting balance (e.g. a credit card debt) cannot be typed here (add an expense instead).
- The first wallet becomes the default wallet.

### Wallet card
Tap a wallet to open its card:
- Totals for "All Time": income and expenses (transfers excluded; debts switched off from totals excluded). Tapping a total opens History for that wallet.
- "Actions": "History", "Transfer", "Add" (new record in this wallet).
- "Manage": "Edit", "Bank sync", "Make default" / "Default wallet".
- An eye on the card (see below).

### Balance
- Balance = initial balance + incomes − expenses ± transfers, all time, **including future-dated records**, from all profiles.
- A balance can go negative.
- Records saved in another currency than the wallet's (e.g. after the wallet's currency was changed) are converted at the current rate; with no rate they count as 0.
- "Total balance" on the Wallets tab = all wallets converted into the main currency at current rates.

### Hide from the total (the eyes)
Tap "Total balance" → "Wallets in the balance": each wallet has an eye. A crossed-out eye leaves that wallet out of the Wallets tab total only. "Home, History and budgets still count it." The eye on a card does the same. Eyes are kept on this phone only (not synced) and survive filter resets. To leave a wallet out of Home/History, use their wallet filter.

### Default wallet
New records go to the default wallet. Change it on the wallet card: "Manage" → "Make default". A record can still be put into another wallet from the record sheet.

### Reorder
Long-press a wallet card and drag it. The order applies to every wallet list on this phone (not synced).

### Edit
Card → "Manage" → "Edit" ("Edit Wallet"): name, additional info, currency, icon, colour. The initial balance is not shown when editing (edit the "Initial balance" record in History instead).
Changing a wallet's currency: existing records keep the currency they were saved in and are converted at the current rate in the balance; nothing is re-written.

### Delete
"Edit Wallet" → "Remove wallet":
- The default wallet first asks "Select new wallet" (the new default).
- A wallet with records asks "Remove wallet?" / "What should happen to records in "X"?": "Move to "Y"" (records move to the default/new default wallet; amounts are converted if the currencies differ; if no rate is available, "Enter conversion rate" asks for one) or "Remove records" (records are deleted).
- A wallet with no other wallet to move to: "Delete wallet?" / ""X" will be deleted together with its N records."
- A wallet without records: "Delete wallet?" / "Are you sure you want to delete "X"?"
- Recurring payments and transfer repeats of the wallet are deleted with it, or moved with the records. Budgets for that wallet show "Needs attention". Bank sources connected to it are disconnected.
- Deleted records are removed after 30 days; there is no undo in the app.

### Bank-linked wallets (brief; details in the imports area)
"Manage" → "Bank sync" connects bank notifications (Android) or Apple Pay / bank notifications through Shortcuts (iPhone) to this wallet; several banks can feed one wallet. Disconnecting keeps the wallet and its records.

### Limits
- No maximum number of wallets found.
- Name required; currency required.

### Cannot do
- No archive (only delete). No "hide wallet everywhere" switch: the eye affects only the Wallets tab total.
- No live bank balance sync (no connection to bank accounts; balances come from your records/imports).
- No negative initial balance in the wallet editor; no credit limit field.
- No wallet-specific owner/profile: wallets are shared by all profiles.
- Wallet order and eyes are per phone.


---

## 4. Categories

### What it does
Every expense and income has a category. Categories have two levels: main categories and subcategories.

### Default categories (fresh install)
- Expenses: Purchases (Online, For House, Shop), Food (Resto, Delivery, Grocery), Beauty, House, Charity, Gifts, Health (Doctors, Medicine), Transport (Taxi, Public, Repairs, Gas), Trips, Lend.
- Income: Work, Gift, Investment, Initial balance.
- Built in: "Transfer" (at the end of both grids) and the hidden "Uncategorized" (one for expenses, one for income).
Names follow the app language.

### Where to manage
"Settings" → "Data" → "Categories" (the category editor, tabs "Expense" / "Income"), or the edit tile in the record sheet's category grid.

### Create
"+" → "Add" sheet: "Category" ("For expenses or income"), "Debt", "Transfer". "Category" → "Create Category", steps "Name" (with suggestions), "Icon", "Color" → save ("Category created"). The type (expense/income) is the tab you are on.
- Icons: 583 icons in 15 groups (Food & Drinks, Shopping & Purchases, Home & Utilities, Transport & Travel, Health & Beauty, Work & Career, Finance & Money, Entertainment, Education, Kids & Family, Pets, Sports & Fitness, Gifts & Charity, Tech & Digital, Other), with search by keywords.
- Colours: 65 colours on a picker of 13 tones in rows, 5 shades each (the "Soft" palette; the same tone names as wallets).

### Subcategories
- Tap a main category in the editor → "Edit Subcategories" sheet → "+" → "Add Subcategory" / "Create Subcategory".
- **Move a category inside another**: in the editor grid, hold a main category over another until the ring closes; it becomes that category's last subcategory, with all its records. Only a main category with no subcategories of its own can move in, only into a category of the same type.
- **Take a subcategory out**: in the subcategory sheet, hold it over "Take out" until the ring closes; it becomes a main category at the end of its tab.
- Depth: **two levels only** (no sub-subcategories).
- Debt categories and transfer categories cannot have subcategories; transfer categories cannot go inside another category.

### Edit, reorder, hide
- Tap a category → "Edit Category": name, icon, colour. The type (expense/income) cannot be changed.
- Reorder: drag tiles in the editor (subcategories in their sheet).
- Hide/show: the eye on a tile. Hidden categories go to the end and are not offered when adding records; their records stay.
- "Icons per row": the header menu sets 2–5 tiles per row (default 3) for every category grid on this phone.

### Delete
The "−" on a tile → "Delete "X"?":
- No records: "It has no records, so it will be deleted." (with its subcategories: "...deleted together with its N subcategories.")
- Has records (or its subcategories do): "Records use it, so it will be hidden instead of deleted. You can bring it back here with the eye icon." Records keep their category.
- Debts inside a deleted category stay, each as its own main category ("The debt inside stays a category of its own, with its records.").
- A transfer category: its repeat stops and is deleted ("The repeat "X" will stop and be deleted"), and merchant rules into it are dropped.
- Budgets on a deleted category show "Needs attention".
- The built-in "Transfer" cannot be edited, moved or deleted.

### "Uncategorized"
A hidden system category. Records without a category go there: imported purchases Wally could not categorise, recurring payments whose category was deleted, data from other sources. Home can show a card "N purchases without a category" with "Sort" to sort them.

### Transfer categories
Own transfer categories ("Piggy bank", "ATM", "Cash" suggestions) are made via "+" → "Add" → "Transfer" ("Between wallets: a piggy bank, an ATM"): steps Name, Icon, Color, "To" ("Money will go to…" a wallet). They fix the destination wallet; the source is the record's wallet. Their tiles carry a "Transfer" pill. Max name length 40.

### Debt categories
Every debt is a category (see Debts). Its tile shows a pill with the % paid ("✓ 100%" when paid off).

### Limits
- No maximum number of categories found.
- Categories are shared by all profiles and synced.

### Cannot do
- No third level (sub-subcategories).
- Cannot change a category from expense to income or back.
- Cannot delete a category that has records (it is hidden instead); no "merge categories" button (moving a category inside another is the closest).
- Cannot use your own image/photo as an icon.
- Cannot edit or delete the built-in "Transfer".


---

## 5. Debts

### What it does
Track money you borrowed ("I owe": a loan, installments, money from a friend) or lent ("Owed to me"). Each debt is a category; what is paid is counted from that category's records.

### Where
"Wallets" tab → "Debts" segment. Plaques "I owe" and "Owed to me" (totals of what is left, in the main currency), debt tiles with a ring, and "Closed · N" for paid-off debts. Empty state: "Note what you borrowed and who you lent to". Debts also appear as category tiles in the record sheet and the category editor.

### Create
1. "Debts" → "New debt" → choose "I owe" ("A loan, installments, or money from a friend") or "Owed to me" ("Gave money, waiting to get it back").
2. "Where the debt will be": "As a category of its own" or inside an existing main category.
3. Editor steps: "Name" (max 40 chars; loan name suggestions for "I owe"), "Icon", "Color", "Details":
   - amount: "How much to pay back in total", and its currency;
   - "Money arrived on…" (I owe) / "Money left from…" (Owed to me): a wallet, or "Nowhere" ("Only the debt, no record in a wallet");
   - the date of that record (an older date for an old loan);
   - "Note" (max 500 chars: "Bank, contract, rate, until what year…");
   - switch "Count as expense" (I owe) / "Count as income" (Owed to me).
4. "Create" ("Debt created").
Also: category editor "+" → "Add" → "Debt".
With a wallet picked, Wally records the money received (I owe) or given (Owed to me) in that wallet. If the debt's currency differs from the wallet's and no rate exists, it cannot be saved (pick another wallet, "Nowhere", or set a rate).

### Paying / getting money back
- Open the debt → "Pay" (I owe) or "Got it back" (Owed to me) → the record sheet opens for a payment of this debt.
- Or add a record in the debt's category: an **expense** pays an "I owe" debt; an **income** pays back an "Owed to me" debt. The record sheet shows what remains ("I still owe X", "Still owed to me: X", "Overpaid by X").
- Payments in another currency are converted at the current rate; without a rate they are left out ("Some spending couldn't be converted").
- When payments reach the amount, the debt closes ("Paid off" / "Returned") and moves to "Closed". Deleting a payment reopens it.
- A recurring payment can pay a debt; it stops automatically once the debt is paid off.

### "Count as expense / income" (debts in totals)
- On: the debt's records count as expenses/incomes on Home, in History totals and in budgets.
- Off: "They stay in History and change the wallet balance, but count in no totals or budgets."
- Default for a new debt: "I owe" on, "Owed to me" off; afterwards a new debt starts with the choice you last saved for that direction (on this phone).
- A record of a switched-off debt shows an explanation and an "Open debt" button.

### Debt details
Tap a debt → its ring, "Paid off X of Y" / "Returned X of Y", the note, and every record of the debt by month (editable/deletable). Pencil → "Edit debt": name, icon, colour, amount, currency, note, switch. The direction and the place cannot be changed. The money-received record is edited as a normal record.

### Delete
"Edit debt" → "Delete debt" → "Delete the debt "X"?" / "Records in History will stay" (+ "The repeated payment will stop" if a repeat pays it). Its category is hidden if it has records, deleted if not.

### Other facts
- Debts of all profiles show on every profile.
- Debt tiles can be reordered by drag (per phone).
- Debt totals are in the main currency.

### Cannot do
- No interest calculation, no payment schedule or due-date reminders (the note is free text).
- No changing a debt's direction after creation.
- No contacts/people linking, no sending reminders to the other person.
- Debts cannot have subcategories.


---

## 6. Transfers

### What it does
Moves money between two of your own wallets. A transfer is two linked records (out of one wallet, into the other). Transfers change balances but are **not** income or expense: they don't count in income/expense totals or budgets. History has a "Transfers" type filter.

### How
- Record sheet → pick the "Transfer" tile (at the end of the category grid) → the keypad's wallet is "from", pick the "to" wallet (swap with the swap button) → amount → save.
- Or wallet card → "Actions" → "Transfer".
- Or pick one of your own transfer categories (e.g. "Piggy bank"): the "to" wallet is fixed by the category ("“X” is set by the category “Y”. For another wallet, pick the category “Transfer”.").
- Needs at least two wallets ("A second wallet is needed").
- An existing expense or income can be turned into a transfer by picking a transfer category when editing it ("The expense becomes a transfer"), and a transfer back into an expense/income.

### Different currencies
- The amount is entered in the "from" wallet's currency. The sheet shows "≈ <amount>" that will arrive in the "to" wallet's currency, converted at the current rate. The received amount is fixed at the moment of saving.
- No rate: "No exchange rate for X yet" (set your own rate in the currency picker to proceed).
- The received amount cannot be typed separately: it is computed from the rate. To match your bank's actual rate, set your own rate for that currency.

### Recurring transfers
Set "Repeatable" in the date sheet; they appear in "Repeatable records" as "From → To · every month". See section 2.

### Cannot do
- No transfers to other people or real bank transfers (Wally only records; no money moves).
- No transfer fee field (add a separate expense).
- No manual "received amount" for cross-currency transfers.


---

## 7. Currencies and exchange rates

### Currencies
- About 160 world currencies are built in (including gold/silver/platinum/palladium), plus every currency and cryptocurrency the rate source lists. The currency picker ("Select Currency") has tabs "Currencies" and "Crypto", search, and "Favorites" (star).
- Each wallet has its own currency. A record can be typed in another currency; it is converted into the wallet's currency at save time and the typed amount is kept as the "Original amount".

### Main currency
- "Settings" → "General" → "Main currency". Used for Home/History totals, the Wallets total, "All wallets" budgets (new ones) and debt totals.
- Changing it: all totals are recalculated at current rates. Records, wallets and existing budgets keep their own currencies. The main currency is a setting of this phone (not synced), so two phones can show totals in different currencies.

### Automatic rates
- Downloaded from public sources (Frankfurter and the open "currency-api" by fawazahmed0), base euro, usually updated once per day by the sources.
- Wally refreshes when Home or Settings opens and the rates are older than 12 hours, and when you change the main currency. Settings shows "Rates updated: …", "Rates outdated: …" or "No rates available".
- Conversion always uses one current rate, not the historical rate of the record's date. "About Exchange Rates" (the "i" in the picker) states rates are for reference only.

### Your own rate (manual rate)
1. Open any currency picker (Settings → "Main currency", the wallet editor's currency, the record sheet's currency, the debt editor).
2. Tap the pencil in the header ("Edit rates").
3. Tap a currency → dialog "X rate" → switch off "Update automatically" → type "1 X = … <main currency>" → "Save".
- The currency then shows the tag "Own" and its rate. Balances, totals and budgets use it everywhere. It is synced to your other phones and the chat connector.
- It never updates by itself. To go back: switch "Update automatically" on and save.
- A currency with no automatic rate ("No automatic rate", shows "—") can be given your own rate, and its records start counting.
- If no rates have downloaded yet and the main currency isn't the euro, a typed rate may say "Saved, not counted yet" / "It counts once exchange rates download, or once you set the euro's rate".
- Rate must be > 0 (max 1 000 000 000 000, up to 8 decimals); otherwise "Enter a valid rate".

### Without a rate
- A record in a currency with no rate counts as 0 in totals and balances until a rate arrives.
- A new record typed in a currency with no rate to the wallet's cannot be saved (the sheet says so).
- Budgets and debts leave such records out and say "Some spending couldn't be converted".
- Moving a deleted wallet's records into a wallet of another currency without a rate asks "Enter conversion rate".

### Cannot do
- No historical rates per date; no rate per single record (except that the record keeps the converted amount fixed when saved).
- No custom/invented currencies that the app does not list.
- No live crypto/stock prices beyond the daily rate source.
- No rate history screen.


---

## 8. Profiles

### What they are
A profile is a label for **who** made a record (e.g. you and your partner using the same Google account on two phones). Each new record is tagged with the active profile ("Author" in record details). Default profile name: "Personal". Onboarding can create profiles ("Who will keep the budget?": "Just me", "The two of us", "The whole family", then names).

### What is shared and what is per profile
- Per profile: only the records' author tag. Home and History have a "Profiles" filter to see who spent what.
- Shared by all profiles: wallets, categories, budgets (budgets count every profile's expenses), debts (every profile sees all debts), recurring records.

### Where / how
"Settings" → the account card at the top (shows your Google e-mail) → "Profiles" sheet:
- Tap a profile to switch to it (new records will be tagged with it).
- "+ New" → "New profile" → name → "Create" ("Profile created").
- Pencil → tap a profile → "Edit profile": rename ("Profile renamed") or "Delete".
- This sheet opens only when the phone is connected to Google Drive; without it the card shows "Connect" / "Shared budget" instead (profiles can still come from onboarding).

### Rules and edge cases
- Names are unique: creating a profile with an existing name switches to that profile; renaming a profile to another profile's name **merges** them (records, budgets, debts and repeats move to the existing one).
- Delete: "Delete profile?" / "Are you sure you want to delete this profile? Records will remain on this device." Its records (and budgets, debts, repeats) move to the profile that is active after the deletion.

### Cannot do
- No separate wallets, categories or budgets per profile; no per-profile privacy (everyone on the account sees everything).
- No inviting another person's Google account: sharing works only by signing in with the same Google account on each phone.
- No profile switch from the record sheet (switch in Settings).

