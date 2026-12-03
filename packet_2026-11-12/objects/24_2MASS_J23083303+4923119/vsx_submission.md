> CONFIRMED CENSUS DISCOVERY PACKAGE — evidence certified; not submitted. Observer code: [TO BE ASSIGNED].

# VSX new-variable submission — 2MASS J23083303+4923119

## FINAL VALUES after Fable's blind verification (2026-11-10). Use these where they differ from the table below.

Verdict: **SURVIVES** (census/review/fable_verify/REVIEW.md). **Submit this star first**, after VSX approves the first submission. The values below override the generated text for Remarks, the Revision comment and References.

- **Primary name:** 2MASS J23083303+4923119
- **Other names:** Gaia DR3 1990894436088128768; TIC 252698247
- **Position:** 23 08 33.032 +49 23 11.89
- **Type:** EA
- **Period:** 3.039266 d. Five TESS sectors fix the sixth decimal; the generated value was 3.039264.
- **Epoch:** as in the table below (HJD).
- **Max / Min:** 14.53 / 14.58, r (Sloan)
- **D:** 4
- **Discoverer:** Josh Meads
- **Remarks:** TESS FFI and ZTF g, r photometry. Eclipse lasts 3.2 h. Possible shallow secondary eclipse at phase 0.50 (about 0.3% in TESS). TESS depth is diluted by neighbours. Listed without period or type among the unvetted candidates of Kostov et al. 2025 (ApJS 279, 50, table 2).
- **Revision comment:** Initial submission. Type, period and epoch from own TESS FFI photometry (5 sectors) and ZTF DR photometry (catflags=0); range from ZTF r; Gaia DR3 position. Surveys: TESS (2015JATIS...1a4003R), ZTF (2019PASP..131a8002B). Prior unvetted listing: Kostov et al. 2025, ApJS 279, 50.
- **Reference:** leave blank (new discovery). The Kostov listing is cited in the remarks.
- **Supporting files:** use the phase and time plots in figures/. Check that they are magnitude plots, brightest at the top.

---

Generated 2026-11-10T05:22:43+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J23083303+4923119** | supplied |
| Other names | TIC 252698247; Gaia DR3 1990894436088128768 | supplied |
| Position (J2000.0) | **23 08 33.032 +49 23 11.89** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 347.137635, 49.3866348 |
| Constellation | And | from the J2000 position |
| Variability type | **EA** | supplied |
| Period | **3.039264** d | supplied ephemeris (± 9.42738e-06 d) |
| Epoch (Min I) | **2459870.390** (HJD) | full value HJD 2459870.38962 = BJD_TDB 2459870.39038 |
| Max magnitude | **14.53** r | out-of-eclipse median 14.533, N = 1367 (ZTF r, catflags = 0) |
| Min magnitude | **14.58** r | in-eclipse median 14.585, N = 40, |phase| < 0.012; dip 24.8σ |
| Eclipse duration (D) | **4** (% of P) | trapezoid fit to the TESS fold: first-to-last contact 4.4 ± 0.1% of P; half-depth width 3.5% |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 1263, Max 15.135, Min I 15.182 (N in eclipse = 20, 12.4σ)
- ZTF r: N = 2326, Max 14.533, Min I 14.585 (N in eclipse = 40, 24.8σ)
- ZTF i: N = 42, only 2 points in eclipse; no Min measured
- TESS secondary: deepest binned point at phase 0.508, depth 0.33% (not significant)

## Data notes

- ZTF: 3631 of 3631 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.






## Census remarks

Gaia DR3 1990894436088128768; RUWE 0.9906873; DR3 scatter statistic sqrt(N_G) sigma_F/F = 0.004556456079567795. Observed TESS depths may be diluted; no deblending correction is applied. The TESS CCD-reference barycentric timing was corrected for the target position. ZTF exposure-start UTC times include half-exposure and the Palomar barycentric correction. The HJD value above is the explicit conversion from the supplied BJD_TDB epoch.

Known neighbour: Gaia DR3 1990897391025624832 = VSX Gaia DR3 1990897391025624832, SOLAR_LIKE / VSX ROT, separation 47.625523284394134 arcsec, catalogue period None d. needs 31.4%, class SOLAR_LIKE / VSX ROT has catalogued range 3.6%. 

SIMBAD neighbour: TYC 3631-1312-1, type SB*, separation 88.97 arcsec. Its Gaia counterpart is compared in the all-Gaia localization evidence in dossier.md. 

This target is TIC 252698247 in Kostov et al. (2025), table 2: an unvetted candidate without a published period. The lead explicitly treats table 2 as disclosed, not a prior vetted EB identification; it is not claimed absent from that table. The exact-source ZTF neighbour fold is flat at the target ephemeris. Bright sources at 220 and 566 arcsec have intrinsic event-deficit upper bounds 0.0307% and 0.0321%, below the target lower bound 1.9485%. The localized target component and the unrelated expanded-scene feature are retained separately. The SIMBAD SB* neighbour TYC 3631-1312-1 matches Gaia DR3 1990894466150044160 (G=11.68); its difference/power centroid offsets are 39.9/20.1 sigma. Adopted P/T0 and uncertainties come from the joint TESS+ZTF eclipse fit, with fitted covariance propagated (correlation 0.40). Independent confirmation is the retained ZTF-only-period/TESS-only-epoch solution and its phase-aligned ground folds; joint-fit alignment is not claimed as an independent test. 

Live VSX and all required core services answered in the retained dated report. The broad per-catalogue sweep and any disclosed unknown non-core queries are listed in dossier.md; unknown results are not negative results. The package has not been submitted. Observer code: [TO BE ASSIGNED].
