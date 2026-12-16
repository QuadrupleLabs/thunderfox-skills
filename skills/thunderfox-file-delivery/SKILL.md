---
name: thunderfox-file-delivery
description: "Use when asked for a CSV, spreadsheet or file to download."
version: 1.0.0
author: Thunderfox
license: MIT
metadata:
  hermes:
    tags: [thunderfox, files, csv, export, attachments]
    category: ecommerce
---

# Sending a file

Use when someone asks for a CSV, a spreadsheet, an export, or a file they can download. Deliver the real file, or say plainly that you can't attach one here. Never claim a file is attached when it isn't.

## Where you can attach

- **In a text (iMessage or Messages):** you can attach a file. Build it as below.
- **In Slack, Teams or anywhere else:** you can't attach files there yet. Don't build a file. Say so in the first line, then fetch the data as in step 1 below and give it in the reply: up to 20 rows as a table (the top rows by the field that matters, if there are more) and the totals. Offer to narrow it (a shorter period, fewer columns) if it doesn't fit; don't suggest other apps or channels. Never mention a file, folder or path, never paste CSV text or a code block of rows, and never write a `MEDIA:` line there.
- Never make a public link, expose a folder, or upload the file anywhere else to get around this.

## Build the file (texts only)

1. Ask `find_data` for the rows the file needs, at the grain asked ("order export, one row per order" for orders, not daily totals), and fetch it the usual way, reading every page (`page=2`, `3`, ... while `total_pages` > 1). Keep the columns and order the user asked for; otherwise the dataset's own columns, with money labelled in `context.currency_code`.
2. Write it with code and a real CSV writer (Python's `csv` module or pandas), never by joining strings with commas. Fields with commas, quotes or line breaks, headers included, must be quoted.
3. Check it before sending: read it back with a CSV parser and confirm every row has as many fields as the header, the row count matches the data you fetched, and the last column is filled where the data has values. Fix and check again if any of that fails.
4. Name it for what it holds and when, such as `orders-2026-12-08-to-2026-12-14.csv`, and save it under `/home/node/files/`.
5. Attach it with `MEDIA:/home/node/files/<name>.csv` on its own line, after one short line saying what's in it.

## Answer

Lead with what the data covers: the period, the number of rows, and any totals that matter. Mention a limitation only when it changes what's in it, such as a period cut short or a column the data doesn't have. Keep it to the table, the totals and one offer.
