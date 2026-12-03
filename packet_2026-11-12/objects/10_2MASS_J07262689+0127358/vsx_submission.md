# VSX new-variable submission — 2MASS J07262689+0127358

Generated 2026-11-12T07:37:49+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J07262689+0127358** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | TIC 318484153; Gaia DR3 3134911923734500736 | supplied |
| Position (J2000.0) | **07 26 26.897 +01 27 35.84** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 111.6120699, 1.4599558 |
| Constellation | CMi | from the J2000 position |
| Variability type | **EW** | supplied |
| Period | **0.336153** d | supplied ephemeris (± 1.5e-06 d) |
| Epoch (Min I) | **2460676.338** (HJD) | full value HJD 2460676.33756 = BJD_TDB 2460676.33835 |
| Max magnitude | **15.36** r | out-of-eclipse median 15.363, N = 345 (ZTF r, catflags = 0) |
| Min magnitude | **15.39** r | in-eclipse median 15.392, N = 77, |phase| < 0.050; dip 8.8σ |
| Eclipse duration (D) | **38** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 37.8 ± 7.6% of P; half-depth width 23.2% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 357, Max 15.891, Min I 15.910 (N in eclipse = 35, 5.0σ)
- ZTF r: N = 677, Max 15.363, Min I 15.392 (N in eclipse = 77, 8.8σ)
- TESS secondary: deepest binned point at phase 0.575, depth 1.61% (not significant)

## Data notes

- astrometry from Gaia DR3 3134911923734500736 (TAP response in raw/)
- ZTF: 1034 of 1034 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
