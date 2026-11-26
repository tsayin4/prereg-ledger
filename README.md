# Pre-registration ledger

Data for the working paper *The Backtest Does Not Rank: Evidence from a Pre-Registered Trial Ledger in Crypto Perpetuals* (Hilmi Tuna Sayın, November 2026). The paper is on SSRN: [link added on upload].

## Files

- `table1.csv`: Table 1 of the paper. Every pre-registered read and discovery gate in order, data frozen on 4 November 2026. Rows 59–67, 71 and 72 are reads that were still pending at the freeze.
- `seals/preregistrations.csv`: one row per pre-registration file (82 files: 80 pre-registrations, one draft and one addendum). For each file it gives the Table 1 rows it covers, the file date, the SHA-256 hash of the file as it stood on 10 November 2026, and when a hash of it was first recorded.
- `seals/SHA256SUMS`: the same hashes as a plain list.
- `seals/SHA256SUMS.ots`: an [OpenTimestamps](https://opentimestamps.org) proof that `SHA256SUMS` existed on 10 November 2026.

The pre-registration texts are not published, because some of them describe strategies that are trading live. Files are labelled P01–P82 for the same reason.

## Checking a pre-registration

If I release a pre-registration text, anyone can check it against this list:

```
sha256sum <released file>   # compare with its line in seals/SHA256SUMS
ots verify seals/SHA256SUMS.ots
```

The second command checks the Bitcoin timestamp. It needs the OpenTimestamps client (`pip install opentimestamps-client`).

## Limits

- File dates are self-recorded.
- The hashes were not lodged with a third party when the pre-registrations were written. The timestamp of 10 November 2026 only proves that the texts have not changed since then. For the reads that were still pending on that date, it also proves the texts existed before the read.
- Hash files became routine on 21 October 2026. For 36 of the 80 pre-registrations, all written before then, no hash was recorded before the read (`hash_first_recorded` = `none before read`). For 18, the hash was first recorded in the lock file written at the read or in my notes.
- In 6 files I added text below the sealed part after the hash was recorded. All six have the result appended after the read. Two also have text added before the read: a power calculation (Table 1, row 23) and a clarified pass threshold (row 24). Both of those reads failed, row 24 under either threshold. `sha256_recorded_at_seal_if_different` gives the hash of the sealed part.
- Some reads did not follow the protocol: one result was known before its pre-registration, one read was re-run after a bug, and some forward reads were made early. Section 2.3 of the paper lists every case. A note there also gives the trial count under a strict reading of my counting rules (N = 2,542 instead of the 2,185 recorded).
