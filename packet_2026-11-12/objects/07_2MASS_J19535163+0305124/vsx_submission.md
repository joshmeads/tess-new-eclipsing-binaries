# VSX new-variable submission — 2MASS J19535163+0305124

Generated 2026-11-12T05:57:02+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J19535163+0305124** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | TIC 387668320; Gaia DR3 4241891193975707520 | supplied |
| Position (J2000.0) | **19 53 51.652 +03 05 12.57** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 298.4652167, 3.0868253 |
| Constellation | Aql | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **1.943344** d | supplied ephemeris (± 6e-07 d) |
| Epoch (Min I) | **2459783.742** (HJD) | full value HJD 2459783.74212 = BJD_TDB 2459783.74289 |
| Max magnitude | **14.32** r | out-of-eclipse median 14.320, N = 573 (ZTF r, catflags = 0) |
| Min magnitude | **15.09** r | in-eclipse median 15.092, N = 24, |phase| < 0.012; dip 100.6σ |
| Eclipse duration (D) | **leave blank** (% of P) | not measured (no TESS data) |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 480, Max 15.311, Min I 16.199 (N in eclipse = 12, 63.4σ)
- ZTF r: N = 1074, Max 14.320, Min I 15.092 (N in eclipse = 24, 100.6σ)

## Data notes

- astrometry from Gaia DR3 4241891193975707520 (TAP response in raw/)
- ZTF: 1554 of 1554 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
