# VSX new-variable submission — 2MASS J18565824+4257064

Generated 2026-11-12T07:37:45+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J18565824+4257064** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | TIC 164675435; Gaia DR3 2105021372228265856 | supplied |
| Position (J2000.0) | **18 56 58.245 +42 57 06.36** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 284.2426891, 42.9517653 |
| Constellation | Lyr | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **6.159051** d | supplied ephemeris (± 1.3e-06 d) |
| Epoch (Min I) | **2459418.048** (HJD) | full value HJD 2459418.04775 = BJD_TDB 2459418.04853 |
| Max magnitude | **14.65** r | out-of-eclipse median 14.650, N = 565 (ZTF r, catflags = 0) |
| Min magnitude | **15.21** r | in-eclipse median 15.211, N = 13, |phase| < 0.007; dip 143.6σ |
| Eclipse duration (D) | **3** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 2.7 ± 0.0% of P; half-depth width 1.5% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 728, Max 15.266, Min I 15.908 (N in eclipse = 16, 138.8σ)
- ZTF r: N = 876, Max 14.650, Min I 15.211 (N in eclipse = 13, 143.6σ)
- TESS secondary: deepest binned point at phase 0.508, depth 13.10% (detected)

## Data notes

- astrometry from Gaia DR3 2105021372228265856 (TAP response in raw/)
- ZTF: 1604 of 1604 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
