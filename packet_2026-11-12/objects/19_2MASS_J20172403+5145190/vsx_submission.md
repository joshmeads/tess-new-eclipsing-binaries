# VSX new-variable submission — 2MASS J20172403+5145190

Generated 2026-11-12T16:49:18+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J20172403+5145190** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | Gaia DR3 2184270803109532160 | supplied |
| Position (J2000.0) | **20 17 24.045 +51 45 18.94** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 304.3501875, 51.7552598 |
| Constellation | Cyg | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **3.178908** d | supplied ephemeris (± 5e-06 d) |
| Epoch (Min I) | **2459811.574** (HJD) | full value HJD 2459811.57442 = BJD_TDB 2459811.57520 |
| Max magnitude | **14.02** r | out-of-eclipse median 14.017, N = 502 (ZTF r, catflags = 0) |
| Min magnitude | **14.18** r | in-eclipse median 14.180, N = 17, |phase| < 0.012; dip 59.1σ |
| Eclipse duration (D) | **leave blank** (% of P) | not measured (no TESS data) |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 770, Max 14.528, Min I 14.698 (N in eclipse = 16, 44.1σ)
- ZTF r: N = 979, Max 14.017, Min I 14.180 (N in eclipse = 17, 59.1σ)

## Data notes

- astrometry from Gaia DR3 2184270803109532160 (TAP response in raw/)
- ZTF: 1749 of 1749 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

- VERIFIER (2026-11-12, round 4): **D measured by hand: enter D = 8 (% of P).** The S55 TGLC file is not on S3, so the package had no TESS fold. vsx-pack's own trapezoid fit (`vsx_pack.fit_duration`, via `new-variable-star/verify_round4/scripts/duration.py`) on the MAST S55 TGLC light curve at this ephemeris gives first-to-last contact 7.56 ± 0.05% of P (half-depth width 5.1%; depth 17%).

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
