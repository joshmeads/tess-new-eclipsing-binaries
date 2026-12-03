# VSX new-variable submission — 2MASS J19005500+2912008

Generated 2026-11-12T05:54:36+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J19005500+2912008** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | TIC 114783509; Gaia DR3 2040768038707508096 | supplied |
| Position (J2000.0) | **19 00 55.020 +29 12 00.52** | Gaia DR3 epoch 2016.0 propagated to J2000.0 (NO proper motion applied); decimal 285.2292492, 29.2001433 |
| Constellation | Lyr | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **0.666675** d | supplied ephemeris (± 4e-07 d) |
| Epoch (Min I) | **2459786.798** (HJD) | full value HJD 2459786.79818 = BJD_TDB 2459786.79896 |
| Max magnitude | **14.34** r | out-of-eclipse median 14.339, N = 567 (ZTF r, catflags = 0) |
| Min magnitude | **14.44** r | in-eclipse median 14.440, N = 93, |phase| < 0.029; dip 54.5σ |
| Eclipse duration (D) | **11** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 11.4 ± 0.2% of P; half-depth width 6.7% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 569, Max 14.974, Min I 15.049 (N in eclipse = 24, 19.9σ)
- ZTF r: N = 1167, Max 14.339, Min I 14.440 (N in eclipse = 93, 54.5σ)
- TESS secondary: deepest binned point at phase 0.508, depth 8.59% (detected)

## Data notes

- astrometry from Gaia DR3 2040768038707508096 (TAP response in raw/)
- no proper motion supplied: the position is the catalogue epoch, not J2000.0
- ZTF: 1763 of 1763 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
