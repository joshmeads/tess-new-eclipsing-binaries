# VSX new-variable submission — 2MASS J18541345+2813221

Generated 2026-11-12T08:32:47+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J18541345+2813221** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | Gaia DR3 2040421834283908992 | supplied |
| Position (J2000.0) | **18 54 13.465 +28 13 22.31** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 283.5561061, 28.222864 |
| Constellation | Lyr | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **0.428160** d | supplied ephemeris (± 9e-07 d) |
| Epoch (Min I) | **2459405.644** (HJD) | full value HJD 2459405.64409 = BJD_TDB 2459405.64487 |
| Max magnitude | **14.77** r | out-of-eclipse median 14.768, N = 748 (ZTF r, catflags = 0) |
| Min magnitude | **14.81** r | in-eclipse median 14.810, N = 120, |phase| < 0.043; dip 24.9σ |
| Eclipse duration (D) | **17** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 17.0 ± 0.4% of P; half-depth width 8.8% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 623, Max 15.252, Min I 15.278 (N in eclipse = 44, 10.9σ)
- ZTF r: N = 1216, Max 14.768, Min I 14.810 (N in eclipse = 120, 24.9σ)
- TESS secondary: deepest binned point at phase 0.492, depth 8.38% (detected)

## Data notes

- astrometry from Gaia DR3 2040421834283908992 (TAP response in raw/)
- ZTF: 1839 of 1839 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
