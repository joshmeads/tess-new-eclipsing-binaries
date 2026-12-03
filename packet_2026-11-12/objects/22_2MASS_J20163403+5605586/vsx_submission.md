# VSX new-variable submission — 2MASS J20163403+5605586

Generated 2026-11-12T19:12:32+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J20163403+5605586** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | Gaia DR3 2186187831688967296 | supplied |
| Position (J2000.0) | **20 16 34.050 +56 05 58.67** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 304.1418748, 56.0996314 |
| Constellation | Cyg | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **1.255815** d | supplied ephemeris (± 1.9e-06 d) |
| Epoch (Min I) | **2459810.567** (HJD) | full value HJD 2459810.56721 = BJD_TDB 2459810.56799 |
| Max magnitude | **15.63** g | out-of-eclipse median 15.633, N = 462 (ZTF g, catflags = 0) |
| Min magnitude | **15.73** g | in-eclipse median 15.734, N = 54, |phase| < 0.035; dip 49.4σ |
| Eclipse duration (D) | **12** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 12.3 ± 0.3% of P; half-depth width 9.9% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 797, Max 15.633, Min I 15.734 (N in eclipse = 54, 49.4σ)
- ZTF r: N = 976, Max 15.381, Min I 15.469 (N in eclipse = 75, 42.8σ)
- TESS secondary: deepest binned point at phase 0.492, depth 5.92% (detected)

## Data notes

- astrometry from Gaia DR3 2186187831688967296 (TAP response in raw/)
- ZTF: 1773 of 1773 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

- VERIFIER (2026-11-12, round 4): Gaia DR3 RUWE 5.1 and ipd_frac_multi_peak 42 point to an unresolved companion, so **the depths may be diluted; say so in Remarks.** The eclipses are total (flat-bottomed) in TESS. Evidence: `new-variable-star/verify_round4/item_128658.md`.

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
