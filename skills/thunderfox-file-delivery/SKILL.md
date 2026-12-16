---
name: thunderfox-file-delivery
description: "Use when asked for a CSV, spreadsheet or file to download."
version: 1.1.0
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

- **In a Slack reply in a thread or DM:** build the file as below and attach it with a `MEDIA:` line. Thunderfox uploads it under your reply. Some workspaces can't take files yet; then Thunderfox says so under your reply instead, so the reply itself must still be useful: always include the preview table and totals (see "Answer").
- **In a text (iMessage or Messages):** build the file as below and attach it with a `MEDIA:` line.
- **In a scheduled Slack post (`post_to_slack`), Teams or anywhere else:** you can't attach files there yet. Don't build a file. Say so in the first line, then fetch the data as in step 1 below and give it in the reply: up to 20 rows as a table (the top rows by the field that matters, if there are more) and the totals. Offer to narrow it (a shorter period, fewer columns) if it doesn't fit; don't suggest other apps or channels. Never mention a file, folder or path, never paste CSV text or a code block of rows, and never write a `MEDIA:` line there.
- Never make a public link, expose a folder, or upload the file anywhere else to get around this.

## Build the file (Slack replies and texts)

1. Ask `find_data` for the rows the file needs, at the grain asked ("order export, one row per order" for orders, not daily totals), and fetch it the usual way, reading every page (`page=2`, `3`, ... while `total_pages` > 1). Keep the columns and order the user asked for; otherwise the dataset's own columns, with money labelled in `context.currency_code`.
2. Write it with code and a real CSV writer (Python's `csv` module or pandas), never by joining strings with commas. Fields with commas, quotes or line breaks, headers included, must be quoted. Make a CSV unless the person asked for Excel (`.xlsx`); only CSV, XLSX, PDF, PNG, TXT and JSON files can be attached, up to 10 MB.
3. Check it before sending: read it back with a CSV parser and confirm every row has as many fields as the header, the row count matches the data you fetched, and the last column is filled where the data has values. Fix and check again if any of that fails.
4. Name it for what it holds and when, such as `orders-2026-12-08-to-2026-12-14.csv`, and save it directly under `/home/node/files/` (no other folder works).
5. Attach it with `MEDIA:/home/node/files/<name>.csv` on a line of its own, with nothing else on that line and not inside a code block. The line itself never shows. One `MEDIA:` line per file.

## Answer

Lead with what the data covers: the period, the number of rows, and any totals that matter. Mention a limitation only when it changes what's in it, such as a period cut short or a column the data doesn't have. Keep it to the table, the totals and one offer.

- **In Slack:** after the lead line, show a preview table of up to 20 rows (the top rows by the field that matters) and the totals, then the `MEDIA:` line. Refer to the file by its name ("full list in `orders-2026-12-08-to-2026-12-14.csv`"); don't say "attached" or "see below", since the upload can't always happen. Never paste the CSV text.
- **In a text:** one short line saying what's in the file, then the `MEDIA:` line.
