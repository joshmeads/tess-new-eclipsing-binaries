# VSX new-variable submission — 2MASS J19235637+4606470

Generated 2026-11-12T08:03:05+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J19235637+4606470** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | Gaia DR3 2127547925940883712 | supplied |
| Position (J2000.0) | **19 23 56.388 +46 06 47.01** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 290.9849503, 46.1130585 |
| Constellation | Cyg | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **11.135552** d | supplied ephemeris (± 3.5e-06 d) |
| Epoch (Min I) | **2459417.442** (HJD) | full value HJD 2459417.44154 = BJD_TDB 2459417.44232 |
| Max magnitude | **14.05** g | out-of-eclipse median 14.054, N = 685 (ZTF g, catflags = 0) |
| Min magnitude | **14.52** g | in-eclipse median 14.522, N = 17, |phase| < 0.006; dip 94.4σ |
| Eclipse duration (D) | **2** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 1.6 ± 0.0% of P; half-depth width 0.9% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 1108, Max 14.054, Min I 14.522 (N in eclipse = 17, 94.4σ)
- ZTF r: N = 1463, Max 13.577, Min I 13.904 (N in eclipse = 13, 73.3σ)
- ZTF i: N = 237, only 4 points in eclipse; no Min measured
- TESS secondary: deepest binned point at phase 0.492, depth 12.72% (detected)

## Data notes

- astrometry from Gaia DR3 2127547925940883712 (TAP response in raw/)
- ZTF: 2808 of 2808 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
