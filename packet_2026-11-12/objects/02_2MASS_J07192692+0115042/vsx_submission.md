# VSX new-variable submission — 2MASS J07192692+0115042

Generated 2026-11-10T22:28:18+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J07192692+0115042** | supplied |
| Other names | TIC 430419081; Gaia DR3 3111660203445168256 | supplied |
| Position (J2000.0) | **07 19 26.939 +01 15 04.19** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 109.8622448, 1.251163 |
| Constellation | CMi | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **2.010196** d | supplied ephemeris (± 2.8e-06 d) |
| Epoch (Min I) | **2458502.809** (HJD) | full value HJD 2458502.80853 = BJD_TDB 2458502.80937 |
| Max magnitude | **15.45** r | out-of-eclipse median 15.453, N = 355 (ZTF r, catflags = 0) |
| Min magnitude | **15.50** r | in-eclipse median 15.502, N = 45, |phase| < 0.021; dip 23.3σ |
| Eclipse duration (D) | **8** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 8.0 ± 0.9% of P; half-depth width 4.8% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 353, Max 15.689, Min I 15.743 (N in eclipse = 19, 18.7σ)
- ZTF r: N = 683, Max 15.453, Min I 15.502 (N in eclipse = 45, 23.3σ)
- TESS secondary: deepest binned point at phase 0.442, depth 5.49% (detected)

## Data notes

- ZTF: 1036 of 1036 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.

## Amended 2026-11-10T22:47:37+00:00

Basis: the independent blind verification new-variable-star/verify_round3/REPORT.md (Opus, round 3, 2026-11-10): SURVIVES WITH CAVEATS, novelty CLEAN

Enter these in place of the values in the table:

- Eclipse duration D: 7 (% of P). Sectors 33 and 87 give 6.9 and 7.4; the table's 8 is from sector 7 alone, whose 30-minute cadence widens the eclipse.

For the Remarks field:

- Secondary minimum (Min II) of equal depth at phase 0.455: an eccentric orbit. A period of 4.0204 d is excluded.
- A 0.17 d variable 26.6 arcsec away (ATO J109.8653+01.2578) contaminates the TESS photometry; the ZTF photometry is unaffected.
- Gaia RUWE 3.59: a close companion within about 1 arcsec is likely, so the eclipse depths may be diluted.
