# VSX new-variable submission — 2MASS J19453645+5427301

Generated 2026-11-12T16:35:51+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J19453645+5427301** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | Gaia DR3 2137898728404287872 | supplied |
| Position (J2000.0) | **19 45 36.448 +54 27 30.15** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 296.4018661, 54.4583751 |
| Constellation | Cyg | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **3.399245** d | supplied ephemeris (± 1.5e-06 d) |
| Epoch (Min I) | **2458724.884** (HJD) | full value HJD 2458724.88383 = BJD_TDB 2458724.88462 |
| Max magnitude | **14.47** g | out-of-eclipse median 14.467, N = 1006 (ZTF g, catflags = 0) |
| Min magnitude | **14.67** g | in-eclipse median 14.666, N = 35, |phase| < 0.011; dip 54.1σ |
| Eclipse duration (D) | **4** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 4.1 ± 0.0% of P; half-depth width 2.5% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 1683, Max 14.467, Min I 14.666 (N in eclipse = 35, 54.1σ)
- ZTF r: N = 2034, Max 14.029, Min I 14.209 (N in eclipse = 38, 48.8σ)
- TESS secondary: deepest binned point at phase 0.508, depth 11.34% (detected)

## Data notes

- astrometry from Gaia DR3 2137898728404287872 (TAP response in raw/)
- ZTF: 3734 of 3734 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
