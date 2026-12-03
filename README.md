# New eclipsing binaries from a TESS full-frame-image search

This repository holds 42 eclipsing and ellipsoidal binaries found in a systematic search of TESS full-frame-image light curves, with ZTF photometry as independent confirmation.

- **Discoverer:** Josh Meads (AAVSO observer code JMJA)
- **Hash commitment:** 2026-11-12 UTC (commit `38bbb8a`), before Gaia DR4 (2026-12-02)
- **Release:** 2026-12-03 UTC, after Gaia DR4

## Contents

| Path | What it is |
|---|---|
| `catalogue/catalogue.csv` | The current catalogue: 42 objects, measured 2026-11-25. One row per object. |
| `catalogue/stars/<n>_<name>/` | Per object: `FORM.md` (VSX field values, remarks, catalogue check), a phase plot and a time-series plot. |
| `catalogue/SHA256SUMS` | Checksums of every file in `catalogue/`. |
| `packet_2026-11-12/` | The packet of 25 objects whose hashes were committed on 2026-11-12, published unchanged. |
| `commitments.csv`, `PACKET_SHA256` | The 2026-11-12 hash commitment. |

The catalogue supersedes the packet. The packet is published so that the commitment can be checked. Its `Min` values for detached systems are the median brightness inside the eclipse and are too bright. The catalogue fits the eclipse instead.

17 of the 42 objects are not in the 2026-11-12 packet. They appear in public for the first time in this release.

## Catalogue columns

The columns follow the AAVSO VSX submission form: name, other names, J2000 position, constellation, type, period and its error, epoch of primary minimum (HJD), magnitude range and passband, eclipse duration as a percentage of the period, remarks and references. Further columns:

- `catalogue_check`: the result of a catalogue search made on 2026-11-25.
  - `CLEAN`: no previous identification as a variable.
  - `REVIEW`: a previous listing or flag exists, as given in `prior_listings` and `gaia_dr3_scatter`.
  - `INCOMPLETE`: a catalogue query failed.
- `prior_listings`: previous catalogue entries. Most are Kostov et al. 2025 table 2, a list of unvetted candidates without periods, or ATLAS-VAR class `dubious`, a candidate variable without an accepted class.
- `gaia_dr3_scatter`: the Gaia DR3 scatter statistic sqrt(N)·σF/F, when it is above 0.06.
- `status`: why an object is held from VSX submission. Three objects are held.
- `packet_2026_11_12_n`: the object's number in the 2026-11-12 packet, if it is there.

The catalogue search covered VSX, SIMBAD, the Gaia DR3 variability and non-single-star tables, VizieR variability catalogues and the TESS high-level science product catalogues. It was made before Gaia DR4 and does not include it.

## Method

1. TESS FFI light curves (TGLC, and TESScut cutouts) are searched with box and Lomb–Scargle periodograms.
2. TESS pixel data place the signal on the target star, and known neighbours are tested as the source.
3. Each candidate goes through blind review.
4. Period, epoch and depth are confirmed with ZTF g and r photometry (`catflags = 0`).
5. The magnitude range comes from ZTF: maximum outside eclipse, minimum from a trapezoid fit to the eclipse.

## How to check the 2026-11-12 commitment

In `packet_2026-11-12/`:

1. Run `sha256sum SHA256SUMS` and compare the result with `PACKET_SHA256`.
2. Run `sha256sum -c SHA256SUMS` to check every file.
3. For object `n`, take its lines from `SHA256SUMS`, join them with newlines plus a final newline, and hash the result. It should equal row `n` of `commitments.csv`.

GitHub received the commit that holds `PACKET_SHA256` and `commitments.csv` on 2026-11-12 at 20:16 UTC. The packet content was not public before this release. The packet's field files keep the local input paths they were built with.

## Licence

The data, tables and figures are released under CC BY 4.0 (see `LICENSE`).
