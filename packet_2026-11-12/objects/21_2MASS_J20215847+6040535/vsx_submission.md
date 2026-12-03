# VSX new-variable submission — 2MASS J20215847+6040535

Generated 2026-11-12T16:49:26+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J20215847+6040535** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | Gaia DR3 2236806735696193152 | supplied |
| Position (J2000.0) | **20 21 58.407 +60 40 53.42** | Gaia DR3 epoch 2016.0 propagated to J2000.0 (NO proper motion applied); decimal 305.4933629, 60.6815044 |
| Constellation | Cep | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **2.685019** d | supplied ephemeris (± 5.6e-06 d) |
| Epoch (Min I) | **2458968.554** (HJD) | full value HJD 2458968.55360 = BJD_TDB 2458968.55439 |
| Max magnitude | **15.08** g | out-of-eclipse median 15.083, N = 716 (ZTF g, catflags = 0) |
| Min magnitude | **15.20** g | in-eclipse median 15.204, N = 38, |phase| < 0.013; dip 16.2σ |
| Eclipse duration (D) | **5** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 5.4 ± 0.1% of P; half-depth width 2.7% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 1167, Max 15.083, Min I 15.204 (N in eclipse = 38, 16.2σ)
- ZTF r: N = 1356, Max 14.457, Min I 14.620 (N in eclipse = 31, 14.4σ)
- ZTF i: N = 239, only 4 points in eclipse; no Min measured
- TESS secondary: deepest binned point at phase 0.508, depth 15.68% (detected)

## Data notes

- astrometry from Gaia DR3 2236806735696193152 (TAP response in raw/)
- no proper motion supplied: the position is the catalogue epoch, not J2000.0
- ZTF: 2762 of 2762 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

- VERIFIER (2026-11-12, round 4): **2.2″ pair: the target owns the eclipses.** The companion Gaia DR3 2236806739990693760 (G 15.55) sits 2.2″ ENE, and TESS pixels cannot separate the two. Evidence for the target:
  - ZTF centroid regression on the ephemeris-predicted flux: slope +0.079 ± 0.061″, where a companion eclipse would swing it towards the companion;
  - the ZTF eclipse (0.16–0.23 mag) sits on the target-centred object;
  - Gaia DR3 photometric scatter is 0.223 on the target against 0.0099 (quiet) on the companion.

  TGLC's alternate eclipse depths appear to swap between S15 and S24; **that is a deblending artefact of the pair**. The raw cutout and ZTF agree on which eclipse is deeper (Min I). **Put in the VSX Remarks**, for example: "2.2 arcsec companion Gaia DR3 2236806739990693760; eclipses on this star (ZTF centroid, Gaia DR3 scatter); depths diluted." The J2000 position has no proper-motion correction, because Gaia DR3 gives a two-parameter solution; say so too. Evidence: `new-variable-star/verify_round4/item_287774.md`.

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
