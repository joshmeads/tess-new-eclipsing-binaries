# VSX new-variable submission — 2MASS J19265647+5056502

Generated 2026-11-12T09:11:34+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J19265647+5056502** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | Gaia DR3 2136141365225243264 | supplied |
| Position (J2000.0) | **19 26 56.480 +50 56 50.29** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 291.7353352, 50.9473019 |
| Constellation | Cyg | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **2.192519** d | supplied ephemeris (± 6e-07 d) |
| Epoch (Min I) | **2459810.968** (HJD) | full value HJD 2459810.96773 = BJD_TDB 2459810.96852 |
| Max magnitude | **13.53** r | out-of-eclipse median 13.531, N = 712 (ZTF r, catflags = 0) |
| Min magnitude | **13.63** r | in-eclipse median 13.633, N = 107, |phase| < 0.014; dip 79.5σ |
| Eclipse duration (D) | **6** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 5.7 ± 0.1% of P; half-depth width 2.9% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 1173, Max 13.925, Min I 13.999 (N in eclipse = 32, 31.3σ)
- ZTF r: N = 1532, Max 13.531, Min I 13.633 (N in eclipse = 107, 79.5σ)
- ZTF i: N = 226, Max 13.393, Min I 13.512 (N in eclipse = 6, 20.0σ)
- TESS secondary: deepest binned point at phase 0.492, depth 4.97% (detected)

## Data notes

- astrometry from Gaia DR3 2136141365225243264 (TAP response in raw/)
- ZTF: 2931 of 2931 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
