# VSX new-variable submission — 2MASS J19122028+4451325

Generated 2026-11-12T08:32:37+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J19122028+4451325** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | Gaia DR3 2103179243576545152 | supplied |
| Position (J2000.0) | **19 12 20.286 +44 51 32.58** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 288.0845247, 44.8590493 |
| Constellation | Lyr | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **7.104040** d | supplied ephemeris (± 4e-05 d) |
| Epoch (Min I) | **2459424.242** (HJD) | full value HJD 2459424.24156 = BJD_TDB 2459424.24234 |
| Max magnitude | **15.59** g | out-of-eclipse median 15.586, N = 709 (ZTF g, catflags = 0) |
| Min magnitude | **15.79** g | in-eclipse median 15.785, N = 15, |phase| < 0.006; dip 51.8σ |
| Eclipse duration (D) | **2** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 2.3 ± 0.0% of P; half-depth width 1.2% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 1170, Max 15.586, Min I 15.785 (N in eclipse = 15, 51.8σ)
- ZTF r: N = 1516, Max 15.101, Min I 15.230 (N in eclipse = 13, 25.5σ)
- ZTF i: N = 238, only 0 points in eclipse; no Min measured
- TESS secondary: deepest binned point at phase 0.492, depth 11.11% (detected)

## Data notes

- astrometry from Gaia DR3 2103179243576545152 (TAP response in raw/)
- ZTF: 2924 of 2924 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
