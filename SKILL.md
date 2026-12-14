---
name: "receipt-organizer"
description: Process receipt photos in the user's Google Drive folder Receipts-Inbox - read each receipt, log FSA/Rx details to the yearly Excel workbook, rename the photo, and move it to the matching year subfolder (Receipts-YYYY). Use whenever the user asks to process, scan, organize, file, or log receipts, run the receipt task, or check Receipts-Inbox for new photos, even if they don't say "skill".
---

# Receipt Organizer

Requires the Google Drive connector (load its tools with tool_search if needed) and the xlsx skill for editing the workbook.

## Folder layout in Drive
- `Receipts-Inbox` holds new receipt photos.
- Year subfolders sit INSIDE Receipts-Inbox, named `Receipts-<year>` (e.g. Receipts-2026). Match by "Receipts" plus the year, since a name may use an underscore (Receipts_2022). Ignore any same-named folders outside Receipts-Inbox.
- If the year folder is missing, create it inside Receipts-Inbox.

## Workflow

### 1. Look and analyze
- List non-trashed files in Receipts-Inbox (search with parentId and trashed = false; include only image/PDF files, skip folders).
- Skip any photo whose original file name already appears in the Photo File column of the workbook.
- Read each photo one by one with read_file_content. The text is OCR and may be garbled; cross-check totals (items + tax = total; FSA items + Rx items = total FSA and Rx) and any reference numbers.
- Extract: store name and number, date and time, card last four digits, Total FSA Items, Total Rx Items, Approved FSA/HRA Amount.
- Never guess. If a date, year or amount is unreadable or does not reconcile, hold that receipt and ask the user. Dates with a cut-off year can sometimes be inferred from the Walgreens reference number (yymm pattern), but say so and confirm.
- Medical/dental receipts without FSA or Rx labels: dental, vision and medical care are generally FSA-eligible, but record only the amount the patient paid after insurance, and exclude card surcharges. Tell the user what you assumed.

### 2. Create or update the Excel workbook and upload it to Drive
- Workbook: `receipts_all_years.xlsx`, one tab per year, tabs in year order. Read the xlsx skill before editing.
- Find it first: search Drive for the title. It normally sits at the top level of My Drive, next to Receipts-Inbox (not inside it). Download it with download_file_content and save it to the working folder. If it is not in Drive, ask the user to attach it; if they have none, create a new workbook.
- New workbook or new year tab layout: header row bold on a light blue fill (DDE6F0), Arial 10, wrapped header with height 42, frozen header row, autofilter over the data, column widths A=32, B=22, C=18, D=16, E=16, F=20, G=44.
- Columns: Store | Date/Time | Payment | Total FSA Items ($) | Total Rx Items ($) | Approved FSA/HRA Amount ($) | Photo File
- Date/Time is a real date-time formatted mm/dd/yyyy hh:mm AM/PM; the three dollar columns use $#,##0.00. Payment looks like "Visa ending 1234". Photo File holds the ORIGINAL Drive file name (used to prevent duplicates).
- Add rows after the last filled row in column A (check column A; never use append on pre-formatted sheets). Extend the autofilter range. Keep fonts and formats consistent with existing rows.
- Save to /mnt/user-data/outputs/receipts_all_years.xlsx and present it to the user.
- Upload to Drive with create_file: title `receipts_all_years.xlsx`, contentMimeType `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`, disableConversionToGoogleType true, no parentId (top level of My Drive), and base64Content set to a file reference `sha256:<hash>:<absolute path>` (get the hash with sha256sum). Upload only after the workbook is saved.
- Drive cannot overwrite file content, so each upload is a new file. After a successful upload, if the previous copy shows canTrash true, trash it with trash_file so only one current copy remains, and tell the user. If it cannot be trashed, give the user its link to delete by hand.

### 3. Rename the photos
- Pattern: `YYYY-MM-DD_<Store>-<StoreNumber>_<CardLast4>.<ext>`, e.g. `2026-10-10_Walgreens-01234_1234.jpg`. If two receipts collide, add `_2`.

### 4. Move the photos
- Move each renamed photo into its Receipts-<year> folder inside Receipts-Inbox, using update_file.
- Before each change, check the file's capabilities: canEdit for rename, canMoveItemWithinDrive for move. If false (or not shown, check with get_file_metadata), Drive will refuse because the connector can usually only change files it created. Skip that file, do not retry, do not make a copy.
- Only rename and move photos that were successfully logged to the Excel file.

## Final report
Give a short table: photo, what was logged, new name, destination. List skipped or refused files with their Drive links and the exact new name and folder so the user can do it by hand. List anything held for a question.
