# Records, Home and History

Adding, editing and deleting records; planned payments; the Home screen; History. UI labels are the English ones; other languages show them translated.

---

## 0. Bottom navigation (the main tabs)

**What it is.** A bar at the bottom of the screen (in landscape, a vertical rail at the side) with five buttons, from left to right:

1. **Home**: the period overview (balance, ring chart, totals).
2. **History**: the list of all records.
3. **+** (a round dark button, read by screen readers as "Add record"): opens the record sheet to add an expense, income or transfer.
4. **Wallets**: wallets, banks, debts.
5. **Settings**.

**Good to know**
- The tabs show **icons only**, with no text under them. The names above are what a screen reader announces.
- Tapping the tab you are already on scrolls that screen back to the top.
- Swiping sideways also moves between tabs: History ↔ Home, History ↔ Wallets, Wallets ↔ Settings. On Home a sideways swipe changes the period, not the tab.


---

## 1. Adding a record (the record sheet)

### 1.1 Overview
**What it does.** It records one expense, income or transfer: a sum, a category, a wallet and a date, plus an optional comment.

**Where.** Tap the round **+** in the bottom bar. The same sheet also opens from:
- a wallet card on **Wallets**: **Add**, for a record in that wallet, or **Transfer**, for a transfer from that wallet;
- a debt's **Pay** / **Got it back** button;
- **Add record** on an empty Home.

**Layout, top to bottom**
- The **Expense / Income** toggle.
- The sum with its currency capsule.
- The comment line (**Add Comment...**).
- Two capsules: the date (shows **Today** at first) and **Category**.
- The number keypad. Its right column holds the **wallet key** (in the wallet's colour and icon) and a tall **Save** key with a check mark.

**Quickest way to add a record**
1. Tap **+**.
2. Type the sum on the keypad.
3. Tap **Save**. If you haven't picked a category yet, the category picker opens, and picking a category saves the record.
4. A toast says **Record added**.

The record goes into your default wallet, is dated "now", and has no comment.

**Defaults of a new record**
- Type: **Expense**.
- Wallet: your default wallet.
- Date: the moment you save.
- Profile: the profile selected in Settings.


### 1.2 The sum and the keypad
**Keys.** Digits 0–9, a decimal point **.**, and an erase key. There are no + − × ÷ keys, so the keypad is not a calculator.

**Rules**
- At most **12 digits** before the point (up to 999 999 999 999).
- At most **2 decimals**, and only one point.
- Typing **0** or **.** first gives "0.".
- A key that breaks these rules is refused: the sum shakes and the phone signals an error.
- Holding the erase key deletes digits faster and faster until the sum is empty.
- You can't type a negative sum. The sign (− for expense, + for income) is shown in grey and set by the type, not typed.
- A sum of 0 can't be saved: **Save** just shakes the sum.

**Paste.** Long-press the sum to show **Paste**, which takes a number from the clipboard.
- It understands "1,234.56", "1.234,56", "123,45" and similar formats.
- Anything that isn't a number makes the sum shake.

**Cannot do**
- Arithmetic in the sum field (no calculator).
- More than 2 decimals when typing.
- Negative amounts.


### 1.3 Expense or Income
- The **Expense / Income** toggle at the top sets the type. Expense is the default.
- Categories belong to one type, so **switching the type clears the chosen category**.
- When a transfer category is chosen, the toggle is replaced by the two wallets of the transfer (see 1.12).


### 1.4 Category and subcategory
1. Tap the **Category** capsule. The **Categories** sheet opens with a grid of the categories of the current type.
2. A category without subcategories is chosen at once.
3. A category with subcategories (a small number on its tile shows how many) opens a second sheet titled "<Name> - Subcategories". There you can pick the main category itself, at the top, or one of its subcategories.

The capsule then shows the category's colour, icon and name. A subcategory is shown as "Parent · Child", for example "Purchases · Online".

**What else is in the grid**
- **Transfer categories** come at the end of the grid: the built-in **Transfer** and any transfer categories you created, such as "Piggy bank".
- **Debts** appear as categories (see 1.11).
- The last tile, **Edit**, opens the category editor. That's where you add categories, debts (**Add** → **Debt**) and transfers (**Add** → **Transfer**).

**Pills under tiles**
- A category with a budget shows how much of the budget is left.
- A debt shows how much of it is paid.

**Order of steps.** You can tap **Save** before choosing a category: the picker then opens, and your pick saves the record.

**Cannot do**
- Put one record in more than one category (no split transactions).
- Add tags.


### 1.5 Wallet
- A new record goes to the **default wallet**.
- To use another wallet for **this record only**, tap the wallet key, the coloured key above **Save** on the keypad. **My Wallets** opens; pick a wallet there. Your default wallet stays the same.
- To change the default wallet, go to **Wallets**, open the wallet's card and tap **Make default**.
- The pencil in **My Wallets** switches to edit mode, where tapping a wallet opens its editor. A new wallet can also be created there (**Create Wallet**).
- A wallet card's **Add** opens the sheet already set to that wallet.


### 1.6 Currency of a record (typing in another currency)
**How to**
1. Tap the currency capsule next to the sum.
2. Pick another currency. There are **Currencies** and **Crypto** tabs, plus **Favorites**.
3. Type the sum in that currency.

**What you see.** The converted amount in the wallet's currency appears under the sum.

**What is saved**
- The record is saved **in the wallet's currency**, at the current exchange rate.
- The amount you typed is kept as the **Original amount**, shown in the record's details in History.
- Picking the wallet's own currency means "no conversion".

**No rate**
- If no exchange rate is available yet (for example, a fresh install while offline), the sheet says "No exchange rate for XXX yet". **Save** only shakes the sum, and nothing is saved.

**Limits**
- In a transfer you can't pick another currency. The sum is always in the "from" wallet's currency.
- Rates come from the app's rate download, or from your own rate set in the currency picker (marked **Own**).


### 1.7 Date and time
**How to**
1. Tap the date capsule.
2. The sheet has two tabs, **Single Date** and **Repeatable**. When editing a saved record, only the date is offered.
3. On **Single Date**, three quick capsules (**Today**, **Yesterday**, **2 days ago**) sit above a month calendar. Tapping a capsule or a day sets the date and closes the sheet.
4. A **Time** row sits between the capsules and the calendar.
   - It shows "**Now** 14:32" until you choose a time.
   - Tapping it opens hour and minute wheels. Tap **Done** to set the time.
   - A grey **Now** capsule on the wheels returns to "the moment of saving". It's available for new records only.

**Rules**
- **Future dates can be picked.** The record then counts in the period of that date (see section 4 for planned payments).
- Without a chosen time:
  - a record dated today gets the moment of saving;
  - a record on another day gets the current time of day.
- Moving an existing record to another day keeps its time of day.
- 12- or 24-hour format follows the **phone's own clock setting**. There's no in-app switch.
- The date capsule shows "Today", "Yesterday", "26 Oct", or "28 Oct 2025" for another year, followed by the time once one is chosen.


### 1.8 Making a record repeat (recurring payments) from the sheet
**Where.** Date capsule → **Repeatable** tab, for new records only. The form (name, how often, days, start, end, time) and when payments are added are explained in money.md (Recurring records).

**Cannot do**
- Turn an existing (already saved) record into a repeat by editing it. The edit\'s date sheet offers single dates only.
- Delete a repeat from the record sheet. Repeats are managed in **Settings** → **Repeatable records**.

### 1.9 Comment
**How to.** Tap **Add Comment...**. A comment sheet opens with a text field and **Done**.

**Suggestions**
- Earlier comments that match the words you typed are offered under the field.
- Up to 10, most used first. Tapping one fills it in.

**Limits**
- Max **100 characters**. A character counter appears from 80 characters.
- A record that came from a bank notification can hold up to 1000 characters (the notification's text).
- A longer comment written elsewhere (for example by the AI connector) opens in full and can be shortened but not made longer.

**On screen.** The comment shows under the sum, at most 2 lines on the sheet.


### 1.10 Profile (who made the record)
- A new record is saved under the profile currently selected in **Settings** (profiles section).
- An edited record keeps its own profile.
- The record's details in History show it as **Author**.

**Cannot do**
- Choose or change a record's profile inside the record sheet. Switch the active profile in Settings before adding.


### 1.11 Budgets while you type
- When the expense touches a budget, a card above the sum shows how that budget would change. It can page through several budgets.
- If saving crosses a limit, the save toast is replaced by **Budget update** with one of these texts:
  - "Spending is close to a budget limit"
  - "A budget limit has been reached"
  - "A budget limit has been exceeded"
- "Some spending couldn’t be converted" appears when some amounts had no exchange rate.
- Transfers and the repeat form don't move budgets.


### 1.12 Debts entered as categories
**Setup.** Each debt is a category. You create one in the category editor: **Edit** tile → **Add** → **Debt** (or from Wallets → **Debts**).

**Paying a debt from the record sheet**
- **I owe** (borrowed): record an **Expense** in the debt's category to pay it back.
- **Owed to me** (lent): record an **Income** in the debt's category when you get money back.
- The same category with the other type is the debt itself being received or given, not a repayment.

**While typing**
- A plaque above the sum shows the debt's ring and what remains: "I still owe X", "Still owed to me: X", or "Overpaid by X".
- Debt tiles show a pill with how much is paid.

**Other entry points.** A debt's **Pay** / **Got it back** buttons open the sheet already set to the right type and category.

**Paid-off debts**
- Fully paid debts are no longer offered in the grid.
- An existing payment of a paid-off debt keeps its category when edited.

**"Count as expense / income" switched off**
- The debt's records still change wallet balances.
- They are shown muted in History, with "Not counted as expense/income" and an ⓘ that offers **Open debt**.
- They are left out of Home totals and budgets.


### 1.13 Transfers (moving money between your wallets)
**How to**
1. Open the sheet with **+**.
2. Tap **Category** and pick **Transfer**, or one of your own transfer categories, at the end of the grid.
3. The **Expense / Income** toggle is replaced by two wallet capsules, "from" → "to", with an arrow between them.
   - With the built-in **Transfer**, tap "to" (shows **Select** until chosen) to pick the destination in **My Wallets**.
   - Tap "from", or the keypad's wallet key, to change the source.
   - The arrow swaps the two wallets.
4. Type the sum and tap **Save**.

You can also start from **Wallets** → a wallet card → **Transfer**: the transfer starts from that wallet.

**Your own transfer categories** (for example "Piggy bank", "ATM", "Cash")
- Each one always goes into its fixed wallet.
- Tapping "to" shows a bubble: "“<wallet>” is set by the category “<category>”. For another wallet, pick the category “Transfer”."
- They are created in the category editor: **Add** → **Transfer**.

**Rules and limits**
- A transfer needs **two wallets**. With only one you get "A second wallet is needed".
- Picking the same wallet on both sides, or no "to", makes **Save** open **My Wallets** for "to".
- The sum is in the "from" wallet's currency. If "to" uses another currency, the sheet shows what arrives. Without a rate: "No exchange rate for XXX yet", and nothing is saved.
- A transfer has no sign and is **not counted** in Home's income/expense totals, the ring, or budgets. It changes the two wallets' balances.
- A transfer can repeat (date capsule → **Repeatable**, no name field).

**Changing an existing record's kind.** In edit, picking a transfer category for an expense or income turns it into a transfer, and vice versa. A note under the top row says so:
- "The expense becomes a transfer"
- "The income becomes a transfer"
- "The transfer becomes an expense"
- "The transfer becomes an income"

When an expense becomes a transfer, the money has already left its wallet, so "from" stays fixed ("The expense has already left “X”: the direction stays").

**Deleting a transfer** deletes both of its halves.


### 1.14 Saving and closing
**Saving**
- **Save** (the check key) saves the record. A second tap while it saves does nothing.
- Toasts: **Record added** for a new record, **Record updated** for an edit, **Repeat updated** for a repeat's own sheet.
- If the save fails, the sheet stays open with your input and says "Couldn’t save — try again".
- A save also triggers a sync to Google Drive if you are signed in.

**Closing without saving** (swipe down, tap outside, or Back) once something is entered asks for confirmation:
- **Close record creation?** (or "Close record editing?", "Close transfer creation?", "Close transfer editing?")
- Message: "All entered data will be lost."
- Buttons: **Close** / **Keep editing**.

If nothing was entered, the sheet just closes.

**Interruptions.** If Android kills the app in the background while the sheet is open, the typed form comes back when you return. Rotating the phone keeps the form too.


**Cannot do (record sheet, summary)**
- Attach photos or receipts (no receipt scanning in the app).
- Add tags or a location.
- Split a payment across categories.
- Enter a negative amount or do arithmetic.
- Pick the profile.
- Change a transfer's currency.
- Add a repeat to an already saved record.

---

## 2. Editing a record

**Where**
1. Go to **History** and tap a record. Its details ("receipt") open under it.
2. Tap **Edit**. The record sheet opens filled in.

Records can also be opened from budget and debt screens.

**What can be changed.** Sum, type, category, wallet, currency of the typed sum, date and time, and comment.

**Rules**
- **Untouched sums stay exact.** The sum field shows every stored decimal (up to 8). If you don't change the sum text, the record keeps its exact stored amount and original currency. It is not re-converted at today's rate, even if you only edited the comment.
- Once you retype the sum, the normal keypad rules apply (2 decimals).
- The date sheet of an edit offers **single dates only**, with no **Repeatable** tab and no **Now** on the time wheels. The record keeps its own time.
- **Records made by a repeat** show "Upcoming payments are changed in “Repeatable records”" under the date. Tapping it closes this record and opens the repeat itself. Editing one payment changes only that payment.
- Editing a bank-notification record's category may ask whether to apply it to future purchases at that shop:
  - "This and new ones" / "Only this one";
  - or whether to move other uncategorized purchases from it too.
- Closing an edit without changes doesn't ask.

**Cannot do**
- Change the profile of a record.
- Turn a saved record into a repeating one.
- Edit a planned (not yet created) payment directly. Its receipt offers only **Edit repeat**.


---

## 3. Deleting records

**One record**
1. In **History**, tap the record.
2. Tap **Delete** (red).
3. Confirm: "Are you sure you want to delete the record?" / "This record will be removed from history. This action cannot be undone." → **Delete**.
4. A toast says **Record deleted**.

**Several at once.** Use multi-select in History (see 7.8).

**What happens**
- There's **no Undo** and no trash or "recently deleted" in the app.
- Technically the record is soft-deleted and synced, so it disappears on all your phones.
- A transfer is deleted with both halves.
- Deleting one payment of a repeat skips that payment and doesn't stop the repeat: the next one still comes on its day, and from version 3.6 the deleted one doesn't come back, on other phones either. In version 3.5 and earlier, a deleted **most recent** payment of a repeat that is still running comes back the next time the app adds repeats; updating Wally fixes it. To stop payments, set an **End** date or delete the repeat in **Settings** → **Repeatable records**. When all of a repeat's records are deleted, it stops creating new ones.


---

## 4. Planned (future) payments

**Where they show.** History only, while the filter panel's **Planned payments** switch is on (on by default; "Upcoming payments of your repeats, in grey and not counted in totals").

**What they are**
- The upcoming payments of your repeats.
- How far ahead: through the end of the period shown, at most one year ahead. For "All Time", up to your latest real record, still capped at one year.

**How they look**
- Grey rows with a paler badge and "Planned · <wallet>".
- A grey line under History's totals ("planned −X / +Y").
- Each day header adds "· planned −850 €".

**What you can do with one**
- Tapping a planned payment shows "Planned for <day>" and the repeat's schedule.
- A payment not yet created has a single button, **Edit repeat**, which opens the repeat.

**Limits**
- Planned payments can't be selected in multi-select.
- They're never counted in totals.

**Single records with a future date**
- These are ordinary records: they count in their period on Home and in the wallet balance, and History shows them as normal rows.


---

## 5. Home

### 5.1 Periods
**The top bar.** Shows the period, for example "January 2025", with ‹ › arrows. Swipe sideways or use the arrows to move between periods.
- The list of periods runs from your **first record's period to your latest record's**.
- An arrow fades at the ends.
- Home opens on the current period, or on the latest period with records if the current one has none.

**Changing the period type.** Tap the period name, or the filter icon, to open **Filters** → **Period**: **Day**, **Month** (default), **Year**, **All Time**, or **Custom** (pick a start and end date).

**Cannot do**
- A week period on Home. History has **This Week**.


### 5.2 Balance and totals
**Top: the balance of the period.** Income minus expenses, labelled "Balance for the month", "Balance for the day", "Balance for the year", "Balance for all time" or "Balance for the period".
- Tapping it opens History for that period.

**Under the ring: Expense and Income totals.**
- Tapping one opens History filtered to that type and period.

**What is counted**
- Everything is in your **main currency**, converted at current rates.
- **Transfers are not counted.**
- Records of debts switched off "Count as expense/income" are not counted.
- A record whose currency has no rate counts as 0.

**Balance carry-over** (switch in Filters): "The remaining balance from each period is carried over to the next". The balance then includes everything before the period.


### 5.3 The category ring
**What it shows.** A **Expense / Income** toggle above the ring chooses what it shows. The ring has a tile per category with its icon and percent. Subcategories are added into their main category.
- Quirk: if a main category has exactly one record in the period and it's in a subcategory, that subcategory is shown itself.

**When there are many small categories.** Icons shrink, and the smallest categories are merged into **Other** (three dots, grey).
- A share below 1% reads "↓1%".
- Percentages are rounded to add up to 100.

**Tapping a tile** opens History on that category (with its subcategories) for the period. **Other** opens all the categories inside it.

**Shortcuts beside the toggle**
- Filter icon: opens **Filters**. A dot shows when filters are on.
- Search icon: opens **History** with the search field open.

**Empty states**
- "No records yet" / "Add an expense or income to see where your money goes" / **Add record**.
- For an empty period: "No records for this period", "No expenses for this period", "No income for this period".
- With filters on: "Nothing matches the filters" + **Reset filters**.


### 5.4 Home filters
**Where.** The filter icon, or a tap on the period name.

**Sections**
- **Period**.
- **Categories**: only categories with records; hidden if none.
- **Wallets** and **Profiles**: shown only when you have two or more.
- **Balance carry-over**.
- **Remember filters**.

The header shows how many filters are on and **Reset**, or "No filters".

**Shared with History.** Categories, wallets, profiles and a custom date range are the same on Home and History. Changing them on one changes the other.


### 5.5 Details
**Where.** The **Details** button under the ring. It opens a sheet titled with the period.

**What's in it**
- **Summary**: Net balance, Total spent, Total income, Savings rate.
- **Top categories**: the 5 biggest spending categories with bars, then **Show N more** / **Hide**. A category with subcategories expands on tap.
- **Dynamics**: a daily (or monthly, for a year) expenses/income chart. Not shown for a single day.
- **Largest transaction**: shown with its day only.
- **Trends**: Average per day, Max day, Min day, Days without spending, Weekend / weekday.
- **Activity**: Count of records, Most frequent category.

A running period counts its days only up to today.


### 5.6 Compare
**Where.** The **Compare** button under the ring.

**What it does**
- Compares the shown period with the nearest earlier period that has records, or a later one if no earlier one does.
- Tap the period capsule in the sheet's header to pick another period from the list.

**Sections**
- **Summary**.
- **Highlights**: top category, largest transaction.
- **Trends**.
- **Activity / Counts**.
- A cumulative chart ("Cumulative expenses" / "Cumulative income", with a toggle) aligning day N of each period.

**Limits**
- A **Custom** period can't be compared: "Comparison isn't available for a custom period. Pick a day, month or year in the filters to compare periods."
- With no other period that has records: **Nothing to compare yet**.
- **All Time** is one period, so there is nothing to compare it with.


### 5.7 Cards that may appear on Home
- "N purchases without a category" + **Sort**: bank-imported purchases waiting for a category. ✕ hides it until a newer one arrives.
- "Bank import stopped — no access to notifications. Tap to allow."
- "<Bank> purchases are now recorded by another device".


---

## 6. Wallet "eyes" (what the Wallets total counts)
The wallet eyes are explained in money.md (Wallets → Hide from the total).

---

## 7. History

### 7.1 Layout
**Top bar.** The title **History** and a round search button.

**Row of chips under the title** (scrolls sideways):
- **Filter (N)**: opens the full filter panel.
- **Reset ×**: shown while any filter is on.
- View chip: **List / By category / Calendar**.
- **Sort**.
- Period chip, for example "This Month".
- **Categories**.
- **Wallets** and **Profiles**: only with two or more.
- **Type**.
- **Total**: hides or shows the totals card.

**Totals card.** Expenses on the left, the net in the centre, income on the right, all in the main currency. A grey "planned" line appears when planned payments exist.

**The list.** Grouped by day. Each day header shows the day and its net. Each row shows:
- the category icon and name;
- under it: the time (if chosen), the repeat frequency, and the comment's first line or shop name, else the wallet;
- the amount in the **record's own wallet currency**.

**Defaults**
- History opens on **This Month**.
- If this month has no records, it opens on all time instead.


### 7.2 Views
- **List**: records by day.
- **By category**: a group per main category with its total. Tap to open it; subcategories are parts you can open in turn.
- **Calendar**: a month grid with each day's balance.
  - Arrows or a swipe move between the months of the period.
  - Tap a day to list only its records; tap it again for the whole month.
  - Empty states: "No records on this day", "No records this month".


### 7.3 Sort
Options: **Date (Newest First)** (default), **Date (Oldest First)**, **Amount (High to Low)**, **Amount (Low to High)**.
- Amounts are compared in the main currency.
- The sort applies in every view.

### 7.4 Filters
**Opened with** the **Filter** chip. In landscape the filter panel stands beside the list.

**Sections, in order**
1. **View**.
2. **Sort By**.
3. **Transaction Type**:
   - **All records**;
   - **Expenses**;
   - **Income**;
   - **Transfers**;
   - **Debts**: all records of every debt's category, including deleted debts;
   - **Bank**: only records Wally created by itself from bank notifications or Apple Pay.
4. **Date Range**: **All Time**, **Today**, **This Week**, **This Month**, **This Year**, **Custom Range**.
5. **Categories**, **Wallets**, **Profiles**.
6. Switches: **Comment as title**, **Planned payments**, **Remember filters**.

**Reset**
- **Reset** in the panel clears all filters *and* the search.
- The **Reset ×** chip clears filters but keeps a typed search.

**Drill-downs.** Opening History from Home (a total or a ring tile) or from a wallet card shows those filters temporarily. They aren't saved, and Home's filters stay as they were.


### 7.5 Search
**How to.** Tap the search button (or the search icon on Home) and type. Matching is case-insensitive.

**What is searched**
- The comment. For bank-imported records, only the line shown in the list, not the whole notification.
- The shop name.
- The category name.
- Wallet names.
- The amount as stored, written like "12.5".
- The date written as "2026-12-18".

**Search and filters**
- The search respects the current filters.
- If more matches exist outside them, a card says, for example, "3 more records in other months" (or "outside the picked dates", "on other days", "in other weeks", "in other years", "without the filters") with **Show**.
- **Show** turns filters off for this search ("Filters are off for this search", **Restore** to turn them back on).
- "Nothing found, even without the filters" means no match at all.

**Cannot do**
- Search by amount ranges, or by an amount in another format (for example "12,50").
- Search the full text of a bank notification.


### 7.6 Record details ("receipt")
**Opening it.** Tap a record to open its details under the row.

**Lines shown**
- **Wallet**, or **From wallet** / **To wallet** for a transfer.
- **Conversion**, when the wallet currency differs from the main currency. It shows the ≈ main-currency value.
- **Original amount**, if typed in another currency.
- **Author** (the profile).
- **Created** (date, and time if set).
- **Comment**.

**Buttons**
- A round button **All records in this category**: lists that category's records over all time. Not shown for the built-in Transfer.
- **Delete**.
- **Edit**.

**Special cases**
- A transfer whose other half is missing says "The other half of the transfer wasn’t found".


### 7.7 Comment as title
**Where.** The switch is in the History filter panel ("Records with a comment show it instead of the category").

**What it does.** Rows that have a comment (or a shop name) are titled by it, with the category in the grey line below.
- It's a display setting, not a filter: never counted, never reset.

### 7.8 Selecting several records (bulk delete)
**How to**
1. **Long-press** a record to start selecting.
2. Tap other records to add or remove them.
3. Long-press a **day header**, a **category header** or a **calendar day** to select all of its records. Do it again to unselect them all.

**While selecting**
- The title reads "N selected", with a cross (**Clear selection**) and a red bin (**Delete selected**).
- The totals card shows only the selected records ("Selected total · N records").
- If some selected records are hidden by filters or the search, it says so, for example "2 of them are hidden by filters".
- Filters, search, sort and view can be changed without losing the selection.

**Deleting**
1. Tap the bin.
2. Confirm "Delete N records?" / "They will disappear from history, totals and budgets." → **Delete**.
3. A toast says "N records deleted". On failure: "Couldn’t delete", and nothing is deleted.

All selected records are deleted, including ones not currently visible. A transfer counts once.

**Ending.** Leaving the History tab, the cross, or Back ends selection.

**Cannot do**
- Bulk change category, wallet, date or type. **Delete is the only bulk action.**
- Select planned payments.


### 7.9 Pull to sync
- When the phone is signed in to Google, pulling the History list down starts a sync.
- Errors say what to do, for example "Google sign-in expired: sign in again in Settings" or "Google storage is full: fix it in Settings".


### 7.10 A shop's (merchant's) payments in History
**How to get there.** Open a merchant from **Shops and services** or from a bank's screen. History then lists that shop's payments over **all time**, for every wallet, profile and type.

**What you see**
- A chip with the shop's name comes first, for example "Rimi ×". Its × removes only the merchant.
- A line above the list shows the name, the number of payments, and the banks they came from.

**When it ends**
- Not remembered: reopening the app, or any other way into History, drops it.
- An ATM withdrawal is a transfer, so a merchant's total can show 0 while its rows are listed.


### 7.11 Remember filters
- Switch in both Home and History filter panels: "Selected filters are saved and restored when you reopen the app".
- When off, filters reset on the next launch.
- **Comment as title**, **Planned payments** and the wallet eyes are kept either way.

---

## 8. Shops and services (merchants)
Shops and services (merchant rules) are explained in imports.md.

---

## 9. Frequently expected but not possible (area summary)
- No calculator in the amount field; no negative amounts; at most 2 decimals typed.
- No receipt photos or attachments, no tags, no location, no split transactions.
- No undo or trash for deleted records. Deletion is final on all synced phones.
- No bulk edit in History, only bulk delete.
- A saved record can't be turned into a repeat. The record sheet can't delete repeats (use Settings → Repeatable records).
- A record's profile can't be changed or chosen in the record sheet.
- A transfer's sum can't be typed in a different currency than the "from" wallet's.
- No week period on Home (History has This Week). A Custom period can't be compared.
- Home totals and the ring never include transfers.
- The 12/24-hour format can't be set in the app; it follows the phone.
- The tab bar has no text labels (icons only).
