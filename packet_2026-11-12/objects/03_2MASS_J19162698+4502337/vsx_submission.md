# VSX new-variable submission — 2MASS J19162698+4502337

Generated 2026-11-12T05:54:19+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J19162698+4502337** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | TIC 158933877; Gaia DR3 2127168182112613248 | supplied |
| Position (J2000.0) | **19 16 26.974 +45 02 33.67** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 289.1123923, 45.042686 |
| Constellation | Cyg | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **4.806839** d | supplied ephemeris (± 4.8e-06 d) |
| Epoch (Min I) | **2459420.057** (HJD) | full value HJD 2459420.05737 = BJD_TDB 2459420.05815 |
| Max magnitude | **15.07** r | out-of-eclipse median 15.074, N = 965 (ZTF r, catflags = 0) |
| Min magnitude | **15.32** r | in-eclipse median 15.325, N = 18, |phase| < 0.007; dip 71.6σ |
| Eclipse duration (D) | **3** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 2.7 ± 0.0% of P; half-depth width 1.5% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 1217, Max 16.346, Min I 16.656 (N in eclipse = 22, 54.2σ)
- ZTF r: N = 1549, Max 15.074, Min I 15.325 (N in eclipse = 18, 71.6σ)
- ZTF i: N = 234, only 4 points in eclipse; no Min measured
- TESS secondary: deepest binned point at phase 0.492, depth 11.85% (detected)

## Data notes

- astrometry from Gaia DR3 2127168182112613248 (TAP response in raw/)
- ZTF: 3000 of 3000 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
