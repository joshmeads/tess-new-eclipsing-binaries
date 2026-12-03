# VSX new-variable submission — 2MASS J07382568+0600582

Generated 2026-11-12T19:12:36+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J07382568+0600582** | Gaia DR3 best-neighbour 2MASS designation (VSX prefers an astrometric-catalogue name) |
| Other names | Gaia DR3 3138833331952519680 | supplied |
| Position (J2000.0) | **07 38 25.688 +06 00 58.34** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 114.6070322, 6.0162046 |
| Constellation | CMi | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **2.289617** d | supplied ephemeris (± 2e-06 d) |
| Epoch (Min I) | **2458505.120** (HJD) | full value HJD 2458505.11962 = BJD_TDB 2458505.12046 |
| Max magnitude | **15.11** r | out-of-eclipse median 15.109, N = 469 (ZTF r, catflags = 0) |
| Min magnitude | **15.29** r | in-eclipse median 15.286, N = 20, |phase| < 0.019; dip 50.4σ |
| Eclipse duration (D) | **7** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 7.3 ± 0.1% of P; half-depth width 4.1% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 344, Max 15.607, Min I 15.812 (N in eclipse = 9, 27.7σ)
- ZTF r: N = 637, Max 15.109, Min I 15.286 (N in eclipse = 20, 50.4σ)
- ZTF i: N = 77, Max 14.954, Min I 15.146 (N in eclipse = 5, 22.4σ)
- TESS secondary: deepest binned point at phase 0.508, depth 14.69% (detected)

## Data notes

- astrometry from Gaia DR3 3138833331952519680 (TAP response in raw/)
- ZTF: 1058 of 1058 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

- VERIFIER (2026-11-12, round 4): **the orbit is 2P = 2.2896 d, resolved by ZTF.** The two eclipses are near-equal (Min II about 85% of Min I), and TESS S7 alone could not separate P from 2P. In ZTF the odd (Min I) eclipses are 18% deeper than the even ones (8.1σ formal, 6.1σ in a bootstrap over nights), and there is no secondary at half of 1.1448 d. **Put in the VSX Remarks**, for example: "Near-equal eclipses; 2P orbit from ZTF depth alternation (Min I 18% deeper)." Evidence: `new-variable-star/verify_round4/item_322657.md`.
- VERIFIER (2026-11-12, round 4): **bright neighbour 11.4″ away** (Gaia DR3 3138833125794467200, G 12.82, 2.3 mag brighter), inside the TESS aperture. A 1% variation of it could mimic the TESS pixel signal, and the pixel fit prefers the target by only Δχ² 155. **ZTF resolves the pair and places the eclipses on the target**: 0.22-mag eclipses on the target's own ZTF objects (74σ per point in r), which a 1% variable 11″ away cannot produce. TESS depths are diluted by that star. **Mention in the VSX Remarks**, for example: "TESS aperture includes a G=12.8 star 11 arcsec away; eclipses localised on this star by ZTF."

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.
