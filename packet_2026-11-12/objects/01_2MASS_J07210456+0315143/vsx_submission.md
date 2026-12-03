# VSX new-variable submission — 2MASS J07210456+0315143

Generated 2026-11-10T12:20:03+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J07210456+0315143** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | TIC 317701811; Gaia DR3 3139169816871390976 | supplied |
| Position (J2000.0) | **07 21 04.568 +03 15 14.30** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 110.2690325, 3.2539727 |
| Constellation | CMi | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **0.676487** d | supplied ephemeris (± 1.2e-06 d) |
| Epoch (Min I) | **2458503.715** (HJD) | full value HJD 2458503.71514 = BJD_TDB 2458503.71598 |
| Max magnitude | **14.40** r | out-of-eclipse median 14.400, N = 398 (ZTF r, catflags = 0) |
| Min magnitude | **14.44** r | in-eclipse median 14.444, N = 78, |phase| < 0.037; dip 21.4σ |
| Eclipse duration (D) | **14** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 14.2 ± 0.3% of P; half-depth width 8.4% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 361, Max 15.104, Min I 15.156 (N in eclipse = 32, 9.0σ)
- ZTF r: N = 687, Max 14.400, Min I 14.444 (N in eclipse = 78, 21.4σ)
- TESS secondary: deepest binned point at phase 0.492, depth 1.92% (detected)

## Data notes

- astrometry from Gaia DR3 3139169816871390976 (TAP response in raw/)
- ZTF: 1048 of 1048 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.

## Amended 2026-11-10T22:47:28+00:00

Basis: the independent blind verification new-variable-star/verify_round3/REPORT.md (Opus, round 3, 2026-11-10): SURVIVES WITH CAVEATS, novelty CLEAN

Enter these in place of the values in the table:

- Min magnitude: 14.45 r. The core of the eclipse (within 0.02 of phase, 44 points) has median 14.449, and the fitted minimum is 14.45; the table's 14.44 is the median over a wider window.
- Period error: 0.0000012 d (the joint TESS and ZTF timing fit, scaled for the timing scatter). An earlier figure of 2.6e-7 d was about five times too small, given the eclipse-timing variations.

For the Remarks field:

- Secondary minimum at phase 0.50, about 0.01 mag deep in ZTF r.
- The G 15.47 star 7.4 arcsec away (2MASS J07210407+0315156) is blended with the target in TESS, so TESS depths are diluted; its own ZTF light curve is flat. The ZTF magnitudes here are of the resolved target.
- Eclipse-timing variations of up to about 20 minutes either way around the linear ephemeris (sector 33 and three ZTF seasons); cause not established.
