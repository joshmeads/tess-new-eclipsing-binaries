# VSX new-variable submission — 2MASS J21514303+3720596

Generated 2026-11-12T05:55:04+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J21514303+3720596** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | TIC 84198719; Gaia DR3 1949879216398949248 | supplied |
| Position (J2000.0) | **21 51 43.029 +37 20 59.71** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 327.9292863, 37.34992 |
| Constellation | Cyg | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **0.508196** d | supplied ephemeris (± 1e-07 d) |
| Epoch (Min I) | **2459848.843** (HJD) | full value HJD 2459848.84320 = BJD_TDB 2459848.84397 |
| Max magnitude | **15.34** r | out-of-eclipse median 15.336, N = 588 (ZTF r, catflags = 0) |
| Min magnitude | **15.40** r | in-eclipse median 15.399, N = 85, |phase| < 0.044; dip 39.6σ |
| Eclipse duration (D) | **17** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 16.9 ± 0.6% of P; half-depth width 10.3% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 595, Max 16.092, Min I 16.146 (N in eclipse = 45, 19.4σ)
- ZTF r: N = 1047, Max 15.336, Min I 15.399 (N in eclipse = 85, 39.6σ)
- TESS secondary: deepest binned point at phase 0.492, depth 9.75% (detected)

## Data notes

- astrometry from Gaia DR3 1949879216398949248 (TAP response in raw/)
- ZTF: 1642 of 1642 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
