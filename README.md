# New eclipsing binaries from a TESS FFI search: hash commitment

This repository timestamps a set of 25 new eclipsing and ellipsoidal binaries found in a systematic search of TESS full-frame-image light curves, with ZTF photometry as independent confirmation. It holds hashes only. The objects themselves (names, positions, ephemerides, light curves and plots) are being submitted to the AAVSO International Variable Star Index (VSX), and the full packet will be published with a DOI.

- **Discoverer:** Josh Meads (AAVSO observer code JMJA)
- **Committed:** 2026-11-12 UTC, the date of the first commit in this repository

## What is committed

- **`commitments.csv`:** one row per object, in packet order.
  - `object_sha256` is the SHA-256 of that object's lines in the packet's `SHA256SUMS` file, joined with newlines plus a final newline. Each line has the form `<sha256 of file>  objects/<n>_<name>/<file>`.
  - Each object's files are its VSX submission sheet, its field values (JSON), and its phase and time plots. Two objects also have a remarks file.
- **`PACKET_SHA256`:** the SHA-256 of the packet's whole `SHA256SUMS` file. That file covers every file in the packet: the 25 object folders, the summary table (`objects.csv`), the summary PDF and the novelty-check summary.

## How to verify, after release

1. Download the released packet.
2. Run `sha256sum SHA256SUMS` and compare the result with `PACKET_SHA256`.
3. Run `sha256sum -c SHA256SUMS` to check every file.
4. For an object `n`, take its lines from `SHA256SUMS` and hash them as described above. The result should equal the row in `commitments.csv`.

## Method, in brief

1. TESS FFI light curves are searched with box and Lomb–Scargle periodograms.
2. Each candidate is checked against VSX, SIMBAD, Gaia DR3 variability and NSS tables, VizieR variability catalogues and the TESS HLSP catalogues.
3. TESS pixel data are used to put the signal on the target star.
4. The candidate goes through blind review.
5. Period and eclipse depth are confirmed with ZTF g and r photometry.

Each object's remarks record dilution by neighbours, the evidence for its period choice, and any listing in unvetted candidate catalogues.
