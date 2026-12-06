# Rotonda Church of Christ: Monthly Statement of Cash Flow

A small web app for preparing, auditing and keeping the church's monthly cash-flow reports, and downloading them as Word files.

## What's here

| Path | What it is |
|---|---|
| `church-report-online/` | The online version, hosted on Firebase at https://monthly-church-report.web.app |
| `church-report-online/public/index.html` | The whole app (one page) |
| `church-report-online/firestore.rules` | Who can read and change what in the database |
| `Church-Report-System.html` | The offline version: open it in a browser, no internet needed |

## Roles

- **Admin**: manages people and logins, sees the activity log (who did what). Shown to others only as "Admin".
- **Treasurer**: creates each month's report, uploads and confirms receipts.
- **Auditor**: checks each expense, asks questions, marks the month as audited.

## Deploying changes

From the `church-report-online` folder:

```
firebase deploy --only "firestore:rules,hosting" --project monthly-church-report
```
