# VSX new-variable submission — 2MASS J19130534+3351426

Generated 2026-11-12T16:36:05+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J19130534+3351426** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | Gaia DR3 2043493663617830656 | supplied |
| Position (J2000.0) | **19 13 05.335 +33 51 42.58** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 288.2722304, 33.861827 |
| Constellation | Lyr | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **5.276903** d | supplied ephemeris (± 7.3e-06 d) |
| Epoch (Min I) | **2459435.162** (HJD) | full value HJD 2459435.16229 = BJD_TDB 2459435.16307 |
| Max magnitude | **13.95** r | out-of-eclipse median 13.947, N = 179 (ZTF r, catflags = 0) |
| Min magnitude | **14.17** r | in-eclipse median 14.168, N = 6, |phase| < 0.009; dip 29.0σ |
| Eclipse duration (D) | **3** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 3.4 ± 0.0% of P; half-depth width 2.0% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 125, only 2 points in eclipse; no Min measured
- ZTF r: N = 360, Max 13.947, Min I 14.168 (N in eclipse = 6, 29.0σ)
- TESS secondary: deepest binned point at phase 0.508, depth 10.64% (detected)

## Data notes

- astrometry from Gaia DR3 2043493663617830656 (TAP response in raw/)
- ZTF: 485 of 485 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s
- MIN I NOT CHECKED (--allow-unchecked-min1): cannot check Min I: too few points at phase 0.5 in ZTF r (0 in the window, 5 needed), so whether this epoch is on the deeper eclipse is not known. Confirm from the plots that the epoch is on the deeper eclipse before submitting
- VERIFIER (2026-11-12, round 4): the primary is identified from TESS, not ZTF. In the TESScut photometry at the final ephemeris, the epoch family is deeper by 5.5σ in S41 (20.5 ± 0.6% against 16.9 ± 0.3%) and by 3.9σ in S54 (19.7 ± 0.7% against 16.9 ± 0.3%). **Put this in the VSX Remarks**, for example: "Min I identified from TESS S41/S54 (alternate eclipses differ at 5.5 and 3.9 sigma); ZTF too sparse at phase 0.5 to check." Evidence: `new-variable-star/verify_round4/item_171919.md`.

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
