# Georgia PSC filing text

Machine-read text of public filings at the Georgia Public Service Commission, for keyword search on the Georgia PSC public records site (records.gapublicservice.org).

This is an independent project. It is not a product or publication of the Georgia Public Service Commission. The Commission's own record is at psc.ga.gov.

The main record, gapublicservice/records, lists every filing and keeps full text for the dockets it follows closely. This repo holds the text of the other filings, read once, so the main record stays small.

## What it keeps

- `text/<n/1000>/<filing>/<attachment>.txt`: the text of each public attachment, extracted by machine (PDF, Word, Excel, rich text, files inside zips; scanned pages by text recognition).
- `filings/<n/1000>/<filing>.json`: for each attachment read, how it was read, a SHA-256 fingerprint of the file as downloaded and when, or why it was not read or held back.
- `progress.json`: how many filings the last run read and how many are left.

## Trade secrets

The same checks as the main record apply. A file whose name carries a trade-secret marker is never downloaded. A file whose properties or text show it is a trade-secret version is not stored, and only the reason is kept. Text that contains trade-secret brackets is marked for a person to confirm the passage is redacted, and is left out of search until then.

## How to check it

Each fingerprint lets anyone download the original from the Commission's filing page and confirm it is the same file. Machine-read text can drop tables, columns or scanned pages; the original file is the record. This archive shows what the Commission posted. It does not show that what a filing says is true.

## How it runs

A nightly job (`.github/workflows/read.yml`) reads the newest unread filings first, one request at a time with a pause between, for up to five hours, then commits what it read. Each run picks up where the last one stopped. The reading code is `harvester/alltext.py` in gapublicservice/records.
