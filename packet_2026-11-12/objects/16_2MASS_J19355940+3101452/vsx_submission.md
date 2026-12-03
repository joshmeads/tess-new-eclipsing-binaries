# VSX new-variable submission — 2MASS J19355940+3101452

Generated 2026-11-12T09:15:21+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J19355940+3101452** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | Gaia DR3 2032790811308396928 | supplied |
| Position (J2000.0) | **19 35 59.409 +31 01 45.25** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 293.9975387, 31.0292361 |
| Constellation | Cyg | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **1.868339** d | supplied ephemeris (± 2.6e-06 d) |
| Epoch (Min I) | **2459433.295** (HJD) | full value HJD 2459433.29492 = BJD_TDB 2459433.29569 |
| Max magnitude | **14.79** r | out-of-eclipse median 14.794, N = 599 (ZTF r, catflags = 0) |
| Min magnitude | **14.90** r | in-eclipse median 14.897, N = 18, |phase| < 0.013; dip 11.6σ |
| Eclipse duration (D) | **5** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 5.0 ± 0.1% of P; half-depth width 2.9% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 623, Max 15.606, Min I 15.719 (N in eclipse = 20, 9.8σ)
- ZTF r: N = 1033, Max 14.794, Min I 14.897 (N in eclipse = 18, 11.6σ)
- TESS secondary: deepest binned point at phase 0.492, depth 7.37% (detected)

## Data notes

- astrometry from Gaia DR3 2032790811308396928 (TAP response in raw/)
- ZTF: 1656 of 1656 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
