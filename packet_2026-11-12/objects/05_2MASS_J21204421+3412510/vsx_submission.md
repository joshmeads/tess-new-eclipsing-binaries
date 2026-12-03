# VSX new-variable submission — 2MASS J21204421+3412510

Generated 2026-11-12T05:54:39+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J21204421+3412510** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | TIC 117542037; Gaia DR3 1855257062477445632 | supplied |
| Position (J2000.0) | **21 20 44.217 +34 12 51.02** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 320.1842364, 34.2141714 |
| Constellation | Cyg | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **11.773273** d | supplied ephemeris (± 4.7e-06 d) |
| Epoch (Min I) | **2459836.569** (HJD) | full value HJD 2459836.56854 = BJD_TDB 2459836.56931 |
| Max magnitude | **13.87** r | out-of-eclipse median 13.868, N = 814 (ZTF r, catflags = 0) |
| Min magnitude | **14.30** r | in-eclipse median 14.303, N = 13, |phase| < 0.006; dip 127.9σ |
| Eclipse duration (D) | **2** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 2.0 ± 0.0% of P; half-depth width 1.2% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 695, Max 14.326, Min I 14.681 (N in eclipse = 10, 101.3σ)
- ZTF r: N = 1211, Max 13.868, Min I 14.303 (N in eclipse = 13, 127.9σ)
- TESS secondary: deepest binned point at phase 0.508, depth 21.62% (detected)

## Data notes

- astrometry from Gaia DR3 1855257062477445632 (TAP response in raw/)
- ZTF: 1906 of 1906 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
