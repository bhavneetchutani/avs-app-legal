---
---
# Privacy Policy

**AVS Books Integration**
Last updated: 24 December 2026

## Summary

AVS Books Integration is a private application that **AVS Freight Services Inc.** ("AVS"), a freight
broker, uses to run its own bookkeeping and payments. It reads and updates AVS's QuickBooks Online
company file, reads transactions and balances from the bank accounts connected to it, and checks them
against AVS's company email and freight records. **Only AVS's own staff use it. AVS does not sell this
data or share it for marketing. Section 5 names the service providers that receive it.**

## 1. Whose data this application handles

AVS's QuickBooks Online company file, company email, freight records and team chats, and the bank
accounts shared with the application when AVS signed in to each bank. Like any company's books and
mail, these records name the customers, carriers, drivers, factoring companies and others AVS deals
with, and include contact and payment details.

The application is not offered to anyone outside AVS. It has no sign-up, no customers of its own and
no way for the public to use it. AVS handles this data for itself, not on Intuit's behalf.

## 2. What data is accessed

**QuickBooks Online.** Through Intuit's Accounting API, and only within AVS's own company file:

- Bills, bill payments, vendors and vendor credits
- Invoices, customer payments, credit memos and customers
- Chart of accounts, items, classes and departments
- Accounting reports: aged payables and receivables, profit and loss, balance sheet, and the general
  ledger, which lists every posted entry
- Company preferences and company information

AVS's AI assistants can also read and update the same company file through a connector made by Intuit,
which also shows the bank transactions QuickBooks has downloaded and holds for review.

The application does not request Intuit's Payments or Payroll scopes.

**Banks, through Plaid.** Plaid's Transactions and Balance products, for every account shared when AVS
signed in to each bank (checking, savings and credit card accounts), including some that AVS's books
do not use:

- Transactions, up to two years back when a bank is connected and new ones as they post: date, amount,
  description, and the other details Plaid returns with a transaction, such as a merchant, a category,
  a location or a check number
- Account balances
- The bank's name, and each account's name, type and last four digits

The application does not request account or routing numbers, account-holder identity data or any other
Plaid product, and its code refuses them. AVS signs in to its banks inside Plaid's own window; the
application never receives or stores a bank login.

**Mercury.** Through Mercury's own API: AVS's Mercury accounts, balances, transactions and statements,
the payees AVS has set up there, including their bank details, and the status of payment requests.

**Company email.** The application reads AVS's company mailboxes and keeps a searchable copy of the
text of the mail and its attachments, so that it can match remittances, invoices and payment
instructions with the books. It can save a draft reply for a person to check and send.

**Freight records.** Loads, customers, carriers, invoices and related documents from AVS's freight
systems: Load Manager, and Alvys, which is replacing it.

**Team chat.** Messages, pictures and files from the Slack and Telegram chats that AVS's team bots
belong to. The application keeps a copy.

## 3. How data is used

To run AVS's own business: recording bills and payments, comparing bank activity with the books,
finding errors and duplicate payments, forecasting cash, preparing carrier payments for a person at
AVS to approve, drafting email replies, answering AVS staff's questions about loads, payments and
balances, and studying AVS's own lanes, costs and customers.

## 4. Where data is stored

On a company Mac, which has full-disk encryption (FileVault), and on a server AVS runs in Google
Cloud, in the United States. Some of the application's jobs already run on the server, including one
that copies company email, and more are moving there.

Bank data read through Plaid is kept in a file that only the account running the application can open: on
the Mac today, and on the server once the job that reads it has moved there.
Parts of it also appear in AVS's reports, team chats and backups.

Some AVS records, such as older exports from QuickBooks, pictures of checks and reconciliation
spreadsheets, are also kept in Google Drive and in Apple's iCloud, in accounts that belong to AVS or its
staff.

The Mac's data, including bank data, copies of QuickBooks data and the copy of company email, is
normally backed up once a day to storage AVS controls in Google Cloud. It is encrypted on the Mac
before it leaves, with a key only AVS holds. Google Cloud also keeps daily copies of the server's
disks.

Logs of the application's requests and their answers are kept on disk for audit and troubleshooting,
and can contain QuickBooks records. The Plaid log records which call was made and its result, never
transaction data or credentials.

## 5. Data sharing

**AVS does not sell or rent this data, publish it, or share it for marketing**, and it gives none of it
to analytics services, advertising networks or data brokers. These service providers receive some of
it, so that AVS can run its own business:

- **Intuit** (QuickBooks Online) holds the company file the application reads and records in, and
  provides a connector to it for AVS's AI assistants.
- **Plaid** connects AVS's banks and delivers the bank data. Plaid's handling of it is described in
  its [End User Privacy Policy](https://plaid.com/legal/#end-user-privacy-policy).
- **Mercury** provides AVS's Mercury accounts. The application reads them and sends Mercury payment
  requests, each built from bills in QuickBooks.
- **Anthropic** provides Claude, the AI assistant AVS uses to build and run the application and to
  answer its staff in chat. What Claude reads, including QuickBooks, bank and email data, is sent to
  Anthropic to be processed, and some of AVS's internal report pages are kept there.
- **OpenAI** provides Codex, an AI assistant AVS also uses to check its records and this application.
  What Codex reads is sent to OpenAI to be processed.
- **Google** provides AVS's company email, shared files and internal ledger spreadsheet (Google
  Workspace), the other Google Drive accounts in section 4, and AVS's server, the encrypted backups and a
  small service for Mercury's payment notices, which passes on only which transaction changed (Google
  Cloud).
- **Apple** stores the records in section 4 that are kept in iCloud.
- **Slack** and **Telegram** carry AVS's internal team chats, where the team bots answer AVS staff's
  questions about loads, payments, payees and bank balances.
- **GitHub** hosts AVS's private code repository. It also holds bookkeeping records, including exports
  from QuickBooks, some bank transactions and images of AVS's checks.
- **Load Manager** and **Alvys** are AVS's freight systems. Each has its own connection to AVS's
  QuickBooks company file, separate from this application.

In AVS's Claude and ChatGPT accounts, the setting that lets the provider use this data to train its AI models
is switched off.

AVS also gives records to the customers, carriers and factoring companies they concern and to its
accountant, for example an invoice, a statement or a payment confirmation, and wherever the law
requires it.

## 6. Credentials

Each credential is kept where the job that uses it runs, on the company Mac or on AVS's server, and moves
with that job. QuickBooks OAuth credentials and tokens are in files that only the account running the
application can open. The keys for Plaid, Mercury and Alvys and the access token for each bank connection
are in the macOS Keychain on the Mac, and in Google Cloud's Secret Manager once their job runs on the
server. After a job has moved, a program on the Mac may still borrow a QuickBooks access token from the
server. Each one works for an hour at most.

The application does not write them to its logs or source code, and uses each one only with the service
it belongs to. Some credential files are included in AVS's backups.

## 7. Retention and deletion

AVS keeps this data for as long as it needs it for its books, its business and the records the law
requires it to keep, and may delete it at any time. The application does not delete it automatically.

Routine backups are kept for up to about a year (daily ones for two weeks, weekly ones for eight weeks,
monthly ones for twelve months), and a deleted backup can be recovered for another 90 days. AVS keeps
some backups it made by hand for longer. Copies of the server's disks are kept for 14 days. Data AVS
deletes stays in older backups until they go, and may remain in its team chats and in the history of
its private code repository. Data already passed to a provider is kept under that provider's terms.

Revoking the application's access in QuickBooks Online ends its use of Intuit's API. Access AVS has
given to other companies, such as the connectors and freight systems in section 5, is separate and is
ended with each of them. Removing a bank connection at Plaid stops new bank data; data already received
stays until AVS deletes it.

## 8. Security

All communication with Intuit, Plaid, Mercury and Alvys uses HTTPS.

Write access to QuickBooks is off in the application unless a job is given it, and the application's
own code has no function that deletes a record from QuickBooks Online.

The Plaid connection is read-only. The application's code refuses every Plaid request other than the
Transactions and Balance reads described above and the steps needed to connect a bank and check its
connection, before a connection opens.

The application does not send money by itself. It asks Mercury for a payment, and a person at AVS must
approve each one in Mercury before any money moves.

## 9. Children's data

The application does not knowingly handle data relating to children, and is not directed at
individuals in any capacity.

## 10. Changes

AVS updates this page, and the date above, when this policy changes.

## 11. Contact

AVS Freight Services Inc.
Cypress, Texas, United States
cj@avsfreight.com
