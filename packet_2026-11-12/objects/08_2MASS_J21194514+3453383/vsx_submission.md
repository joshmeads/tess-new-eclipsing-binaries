# VSX new-variable submission — 2MASS J21194514+3453383

Generated 2026-11-12T06:34:38+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J21194514+3453383** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | TIC 117394680; Gaia DR3 1855341900978304768 | supplied |
| Position (J2000.0) | **21 19 45.140 +34 53 38.21** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 319.938082, 34.8939464 |
| Constellation | Cyg | from the J2000 position |
| Variability type | **EW** | supplied |
| Period | **0.327291** d | supplied ephemeris (± 4e-07 d) |
| Epoch (Min I) | **2458723.882** (HJD) | full value HJD 2458723.88198 = BJD_TDB 2458723.88276 |
| Max magnitude | **14.72** r | out-of-eclipse median 14.720, N = 691 (ZTF r, catflags = 0) |
| Min magnitude | **14.81** r | in-eclipse median 14.809, N = 145, |phase| < 0.050; dip 44.3σ |
| Eclipse duration (D) | **31** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 31.1 ± 0.9% of P; half-depth width 17.1% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 694, Max 15.171, Min I 15.257 (N in eclipse = 69, 34.1σ)
- ZTF r: N = 1200, Max 14.720, Min I 14.809 (N in eclipse = 145, 44.3σ)
- TESS secondary: deepest binned point at phase 0.508, depth 8.88% (detected)

## Data notes

- astrometry from Gaia DR3 1855341900978304768 (TAP response in raw/)
- ZTF: 1894 of 1894 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
