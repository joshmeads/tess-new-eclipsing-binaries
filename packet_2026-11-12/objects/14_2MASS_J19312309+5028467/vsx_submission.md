# VSX new-variable submission — 2MASS J19312309+5028467

Generated 2026-11-12T08:33:47+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J19312309+5028467** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | Gaia DR3 2135914350434442240 | supplied |
| Position (J2000.0) | **19 31 23.083 +50 28 46.87** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 292.8461786, 50.4796862 |
| Constellation | Cyg | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **7.588496** d | supplied ephemeris (± 8e-06 d) |
| Epoch (Min I) | **2459272.204** (HJD) | full value HJD 2459272.20365 = BJD_TDB 2459272.20443 |
| Max magnitude | **14.73** r | out-of-eclipse median 14.733, N = 665 (ZTF r, catflags = 0) |
| Min magnitude | **14.84** r | in-eclipse median 14.842, N = 9, |phase| < 0.006; dip 20.7σ |
| Eclipse duration (D) | **2** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 2.4 ± 0.1% of P; half-depth width 1.5% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 744, Max 15.159, Min I 15.245 (N in eclipse = 7, 12.3σ)
- ZTF r: N = 1066, Max 14.733, Min I 14.842 (N in eclipse = 9, 20.7σ)
- ZTF i: N = 62, only 0 points in eclipse; no Min measured
- TESS secondary: deepest binned point at phase 0.492, depth 7.00% (detected)

## Data notes

- astrometry from Gaia DR3 2135914350434442240 (TAP response in raw/)
- ZTF: 1872 of 1872 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
