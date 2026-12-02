# Forecast ledger fingerprints

Timestamped SHA-256 fingerprints of a private, append-only ledger of locked forecasts. They show that a
ledger existed in exactly this form when the fingerprint was published. The ledger itself is not here.

- `anchors.csv`: one row per publication (number of lines, hash of the last line, hash of the whole file).
- `line_hashes_*.txt`: the SHA-256 of each line's exact bytes, without its newline.

To check a ledger released later: the first N bytes must hash to `ledger_file_sha256`, where N is
`ledger_bytes`, and each line must hash to the value listed. A fingerprint proves a line existed by its
publication date. It does not prove a line was written before then, and says nothing about accuracy.
