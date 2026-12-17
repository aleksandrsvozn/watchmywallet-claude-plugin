# The "Wally: Budget Tracker" connector for ChatGPT and Claude
## 2.1 What it is

A connector (MCP server at https://mcp.watch-my-wallet.com/mcp) that lets ChatGPT or Claude read and change your Wally budget. It is free.

- It works on the same data as the phone: the encrypted backup Wally syncs to your Google Drive's private app folder.
- It can only see Wally's own folder in your Drive, not your other files.
- It only records. It never pays, moves money or connects to banks.

**In the app:** Settings → Data → **ChatGPT and Claude**.
- "Ask how much you spent and add expenses, income and transfers right in ChatGPT or Claude. The chat works with the data you sync to Google Drive."
- It shows which Google account to use ("Connect Wally there with this Google account:").
- Buttons: **Open in ChatGPT**, **Open in Claude**, **How it works** (opens watch-my-wallet.com/connect-ai.html) and **Sync now**.
- Without Google Drive sync on the phone, it says "Google Drive sync is not connected on this device. Connect Google to start." with **Connect Google**.


## 2.2 How to connect

- **ChatGPT** (web and apps): open Wally in ChatGPT's catalog (Open in ChatGPT) and tap **Connect**. Sign in with Google, **the account you use in the Wally app**, and keep the Google Drive box ticked. If ChatGPT doesn't pick Wally by itself, say "in Wally, add coffee 4.50".
- **Claude** (web, Desktop, mobile): open claude.ai/directory/connectors/wally-budget-tracker (Open in Claude) → **Connect** → sign in with Google, same rules.
- **Claude Code:**
  - Plugin: `/plugin marketplace add aleksandrsvozn/watchmywallet-claude-plugin`, then `/plugin install wally-budget-tracker@watchmywallet`, then `/mcp` and sign in with Google.
  - Server only: `claude mcp add --transport http wally https://mcp.watch-my-wallet.com/mcp`.
- **The Drive box:** if it's left unticked on Google's screen, the connector shows "Wally needs its folder in Google Drive" and asks you to tick "See, create and delete its own configuration data in your Google Drive".

**Which Google account:**
- Use the one the phone syncs with (Settings → Google Drive).
- If the chat says the account has no Wally wallet yet and names an unexpected email, remove the connector and connect again with the right account.
- Signed in to the app with Apple, or not signed in: connect Google Drive in the app first (Settings → ChatGPT and Claude → **Connect Google**).

**Starting without the app:** the first expense you add in the chat creates a wallet in its currency with Wally's standard categories. Install the app later, sign in with the same Google account, and everything is there.

## 2.3 Sync timing with the phone

- **Chat to phone:** changes reach the phone at the app's next sync, which runs when the app is opened (comes to the foreground) or right away with Settings → ChatGPT and Claude → **Sync now**. Pulling down History's list also syncs. Android has no periodic background sync.
- **Phone to chat:**
  - Records you add on the phone reach the chat after the phone syncs. A sync starts shortly after each change, imports included.
  - Android bank imports sync even with the app closed.
  - On iPhone, purchases imported while the app is closed may reach the chat only after the app is next opened.
- **Recurring payments** set in the chat: the chat writes the first payment. The phone adds each next one on its day when the app is opened.
- **"Another Wally change is still being saved"** or **"The Wally app was syncing at the same moment"**: try again in a few seconds.

## 2.4 Tools: what each can and can't do

**Reading**

| Tool | What it does | Limits / notes |
|---|---|---|
| list_categories | Your categories (expense/income, subcategories) and transfer categories | Read only; can't create categories |
| list_wallets | Wallets with balances, the default wallet, the total in the default currency; shown as a balance card | A wallet with no exchange rate counts as nothing in the total |
| list_profiles | Your profiles (people or budgets tracked separately) | Read only |
| query_records_aggregate | Totals by category, subcategory, month, day or wallet over a date range; pie or line chart | Transfers never counted; records with no rate are listed as unconverted; at most 100 groups; debts switched off "Count as expense / income" are left out |
| query_cash_flow | Income vs expenses per month, net, savings rate | Default: last 6 months; at most 36 months |
| list_budgets | Each budget's limit, spent, remaining, percent, days left, status | Budgets count every profile's spending |
| list_recurring | Recurring payments and transfers, next date, monthly totals | — |
| search_records | Find records by date, type, category, wallet, profile, text (comment, bank shop, category name), amount; deleted ones too | Default 20, at most 50 per call |

**Writing records**

| Tool | What it does | Limits / notes |
|---|---|---|
| add_records | Adds expenses or income; cards with an **Undo** button | **1 to 20 records per call.** Amount > 0, at most 2 decimals. Date between 2000-01-01 and one year from today. Goes to the default wallet unless named. Another currency is converted like in the app. Not into "Debts" or transfer categories |
| add_transfer | Records a transfer between two of your wallets as a linked pair | Bookkeeping only. The built-in Transfer needs the destination wallet |
| update_record | Changes amount, currency, category, wallet, date, time, comment, or expense↔income of one record | Can't turn an expense or income into a transfer. Changing an imported bank record's category may ask "this and new ones / only this one", like the app |
| delete_records | Deletes 1 to 50 records | Restorable for 30 days. Deleting one half of a transfer deletes both. Doesn't stop a recurring payment |
| restore_records | Brings back records deleted within 30 days | Not if their wallet was deleted (restore the wallet in the app first) |

**Budgets**

| Tool | What it does | Limits / notes |
|---|---|---|
| create_budget | A spending limit for all expenses or one category, all wallets or one, weekly/monthly/yearly/custom | Default: monthly from the 1st, all wallets, alerts on. Refused if it overlaps a budget of the same category, wallet and period |
| update_budget | Changes a budget | Same overlap rule |
| delete_budget | Deletes a budget | Records untouched; restorable for 30 days |
| restore_budget | Brings a deleted budget back | Not if an overlapping budget now exists or its category or wallet is gone |

**Recurring payments**

| Tool | What it does | Limits / notes |
|---|---|---|
| create_recurring | A repeating expense, income or transfer (every N days, weeks, months or years; weekdays; a day of the month; "2nd Tuesday"), or "make this record monthly" | Start within the last 12 months or the next year. A past start makes the phone add every payment since then. A repeating transfer needs the latest app version |
| update_recurring | Changes amount, category, wallet, comment, schedule, end | Some changes need a phone on the latest Wally version (else "update the app") |
| delete_recurring | Stops it | Asks whether past payments stay or go; restorable for 30 days |
| restore_recurring | Brings it back with the payments deleted with it | The phone adds the days it missed |

**Setup**

| Tool | What it does |
|---|---|
| setup_account | Creates the first wallet (and on an empty Drive, a profile and the standard categories) with your own name or a starting balance. Usually not needed, since the first add_records does it |

## 2.5 Limits

- **500 tool calls per user per day.** After that: "The daily limit of 500 Wally requests is reached. It resets at midnight UTC."
- Exactly the same write sent again within about 15 seconds is not written twice. To really add the same thing twice, change the comment or time.
- Deleted records, budgets and recurring payments can be restored for **30 days**.
- Search: at most 50 records per call. Adding: 20 per call. Deleting or restoring: 50 ids per call.
- If the phone runs a Wally version newer than the connector knows, the connector can read but won't write ("…saved by a newer app version…"). Make the change in the app.
- Time zone: the chat passes it, or the connector remembers the last one reported; without one it uses UTC, so "today" may differ near midnight.

## 2.6 Errors the chat may relay

| Error | Meaning | What the user does |
|---|---|---|
| NO_DATA "The Google account X has no Wally wallet yet." | That Google account has no Wally data | The first record creates a wallet. If Wally lives in another account, reconnect with that account |
| ACCOUNT_DELETED | The account was deleted in the app; the chat was signed out | Signing in to the app with that Google account starts over; then connect the chat again |
| SIGNED_OUT "Google access to Wally was revoked." | Google access was removed | Reconnect Wally in the chat app's settings |
| DRIVE_REFUSED | Drive storage full, or access removed | Free Google storage, or reconnect |
| CONFLICT | The app was syncing, or data is in an unusual state | Wait a few seconds; or open the app and sync |
| RATE_LIMITED | 500 calls today | Wait until midnight UTC |

## 2.7 Cannot do (connector)

- Can't create or edit **wallets** (except the very first one), **custom categories**, **transfer categories**, **profiles** or **debts**. These are set up in the app (https://www.watch-my-wallet.com/go). Records can't go into "Debts".
- Can't connect banks, read bank notifications or start imports.
- Never moves money, pays, or contacts a bank. Transfers, budgets and recurring payments are bookkeeping only.
- Can't turn an expense or income into a transfer.
- Can't restore anything deleted more than 30 days ago.
- Doesn't push changes to the phone instantly; the phone must sync.
- Can't use a Google account other than the one connected. Switching means removing the connector and connecting again.
- Works only with Google Drive sync. A phone signed in only with Apple must connect Google first.

## 2.8 Privacy, disconnecting, deleting

- The connector reads and writes your encrypted Drive backup only while it answers. The website says it "keeps no copy of your data". In code, a decrypted copy may stay in the server's memory for up to 5 minutes between calls (not stored).
- What you type goes to OpenAI or Anthropic under their terms.
- **Disconnect:** remove Wally in ChatGPT's or Claude's connector or app settings.
- **Revoke Google access:** myaccount.google.com/permissions. This also stops the app's sync until you sign in again.
- **Delete data:** Settings → Delete account in the app.
- Support: support@watch-my-wallet.com.

---

