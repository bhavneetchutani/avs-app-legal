---
---

# AVS Books Integration

A private, internal bookkeeping application used by **AVS Freight Services Inc.** to manage its own
accounting records in QuickBooks Online.

## What it does

Reads and records AVS's own bills, bill payments, vendors and invoices through Intuit's Accounting
API, and produces reconciliation reports. It runs locally on AVS-controlled hardware.

## Who can use it

**No one but AVS.** This application is not distributed, not offered for sale or subscription, and
has no public sign-up. It has a single operator and accesses only AVS's own company file.

## Connecting and disconnecting

The application is authorised through Intuit's standard OAuth flow by the AVS QuickBooks
administrator. Access can be revoked at any time from within QuickBooks Online:

**Settings → Apps → AVS Books Integration → Disconnect**

Disconnecting immediately ends all further data access. Reconnecting uses the same OAuth
authorisation flow.

## Documents

- [End-User License Agreement](eula)
- [Privacy Policy](privacy-policy)

## Contact

AVS Freight Services Inc. · Cypress, Texas · cj@avsfreight.com
