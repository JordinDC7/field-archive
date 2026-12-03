# How Field Archive captures public data

This describes the process as it runs today. It is a factual description, not legal advice.

## What is captured
- The public, unauthenticated data layers and catalog entries listed in `tools/endpoints.json`.
- For each layer: its metadata, its list of record IDs, and every record.

## How
1. A scheduled job on GitHub's servers runs `tools/snapshot.py` every 6 hours. It can also be started by hand.
2. Each request is a plain read (HTTP GET) with no login, token or cookie. A layer that answers "Token Required" is logged and left alone.
3. The exact bytes of each response are written to a new folder named with the UTC time, `snapshots/<YYYYMMDDTHHMMSSZ>/`.
4. `requests.json` records, for every request: the URL, the UTC time, the HTTP status, any API error, the size and the SHA-256 fingerprint.
5. `SHA256SUMS.txt` lists the fingerprint of every file.
6. `tools/keep_if_changed.py` compares the new data files with the previous capture. If nothing differs the new folder is discarded; otherwise it is committed to the repository. The commit carries GitHub's own timestamp.
7. Files are never edited after capture. Site figures are recomputed from them by `tools/build_data.py`.

## What this does and does not show
- It shows what the server returned at the recorded time, and that the stored copy has not changed since (fingerprints).
- It does not show that the agency's data is correct, or when the agency made a change between two captures; only that the change happened between them.
- Time comes from the job runner's clock (UTC) and GitHub's commit time.

## Verifying
Download any file, compute its SHA-256, and compare with `SHA256SUMS.txt`, the Archive page and the request log. `tools/export_evidence.py` packs a capture with these instructions.

## Known limits
- Captures before Dec 3, 2026 were made by hand with the same tools and are held outside this repository.
- Agency web pages listed in `tools/pages.json` are fetched on the same schedule. A version (original HTML plus extracted text) is kept only when the readable text changes; cosmetic changes to the page code are ignored. PDFs are fingerprinted and linked, not stored.
- Timestamps are not yet anchored with an independent timestamping service.

## Independent timestamps
After each capture run, `tools/timestamp.py` writes an anchor file listing the SHA-256 of every snapshot manifest and saved page, and timestamps the anchor with OpenTimestamps (Bitcoin blockchain). Only the anchor's hash is sent to the public calendar servers; no content leaves the project. The anchor and its `.ots` proof are published under `timestamps/`. To check: download both, then run `ots verify anchor-....txt.ots` or drop them on opentimestamps.org. A proof shows the anchor existed no later than the block time; it does not prove what an agency's server sent.
