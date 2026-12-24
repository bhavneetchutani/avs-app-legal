---
---

# AVS Books Integration

A private, internal application that **AVS Freight Services Inc.** ("AVS"), a freight broker, uses to
run its own bookkeeping and payments with QuickBooks Online.

## What it does

Reads and records AVS's bills, bill payments, vendors, invoices and customer payments through Intuit's
Accounting API, compares them with AVS's bank accounts, company email and freight records, and produces
reconciliation reports. It runs on a company Mac and on a server AVS runs in Google Cloud, in the
United States.

## Who can use it

**Only AVS's own staff.** This application is not distributed, not offered for sale or subscription, and
has no public sign-up. In QuickBooks Online it accesses only AVS's own company file. Like any company's
books, AVS's records name the customers, carriers and others it deals with. The
[Privacy Policy](privacy-policy) says what is held and which service providers receive it.

## Connecting and disconnecting

The application is authorised through Intuit's standard OAuth flow by the AVS QuickBooks
administrator. Access can be revoked at any time from within QuickBooks Online:

**Integrations → Manage integrations → AVS Books Integration → Action → Disconnect**

Disconnecting ends the application's use of Intuit's API. It does not end the connections AVS has made
separately, such as those to its banks, freight systems and AI assistants, which are ended with each of
them. Data already received stays until AVS deletes it. Reconnecting uses the same OAuth authorisation
flow.

## Documents

- [End-User License Agreement](eula)
- [Privacy Policy](privacy-policy)

## Contact

AVS Freight Services Inc. · Cypress, Texas · cj@avsfreight.com
