# VSX new-variable submission — 2MASS J21122558+6258069

Generated 2026-11-12T16:49:21+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J21122558+6258069** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | Gaia DR3 2196136766951924608 | supplied |
| Position (J2000.0) | **21 12 25.586 +62 58 06.88** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 318.1066087, 62.9685771 |
| Constellation | Cep | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **0.746977** d | supplied ephemeris (± 2.8e-06 d) |
| Epoch (Min I) | **2458969.576** (HJD) | full value HJD 2458969.57628 = BJD_TDB 2458969.57707 |
| Max magnitude | **15.08** r | out-of-eclipse median 15.075, N = 602 (ZTF r, catflags = 0) |
| Min magnitude | **15.24** r | in-eclipse median 15.239, N = 122, |phase| < 0.029; dip 37.4σ |
| Eclipse duration (D) | **11** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 11.1 ± 0.3% of P; half-depth width 6.6% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 780, Max 16.258, Min I 16.439 (N in eclipse = 54, 28.8σ)
- ZTF r: N = 1256, Max 15.075, Min I 15.239 (N in eclipse = 122, 37.4σ)
- TESS secondary: deepest binned point at phase 0.492, depth 8.46% (detected)

## Data notes

- astrometry from Gaia DR3 2196136766951924608 (TAP response in raw/)
- ZTF: 2036 of 2036 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
