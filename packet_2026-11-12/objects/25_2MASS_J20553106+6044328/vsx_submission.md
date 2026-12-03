> CONFIRMED CENSUS DISCOVERY PACKAGE — evidence certified; not submitted. Observer code: [TO BE ASSIGNED].

# VSX new-variable submission — 2MASS J20553106+6044328

## FINAL VALUES after Fable's blind verification (2026-11-10). Use these where they differ from the table below.

Verdict: **SURVIVES WITH CAVEATS** (census/review/fable_verify/REVIEW.md). **Submit this star second.** The values below override the generated text for Max, Type, Remarks, the Revision comment and References.

- **Primary name:** 2MASS J20553106+6044328
- **Other names:** Gaia DR3 2194070544084284032; TIC 352948288
- **Position:** 20 55 31.065 +60 44 32.87
- **Type:** ELL|EW
- **Period:** 0.341655 d
- **Epoch:** as in the table below (HJD).
- **Max / Min:** **14.81** / 14.86, r (Sloan). Max is corrected from 14.82: the out-of-eclipse median is a mid-level for a continuous variable, and the light curve peaks at 14.81.
- **D:** leave blank
- **Discoverer:** Josh Meads
- **Remarks:** TESS FFI and ZTF g, r photometry. Double wave with unequal minima (Min II 14.84 r) and variable unequal maxima. No eclipses resolved; may be a low-inclination EW. Gaia DR3 RUWE = 13.7: probable unresolved companion, so the amplitude is likely diluted.
- **Revision comment:** Initial submission. Type, period and epoch from own TESS FFI photometry (11 sectors) and ZTF DR photometry (catflags=0); range from ZTF r; Gaia DR3 position. Surveys: TESS (2015JATIS...1a4003R), ZTF (2019PASP..131a8002B).
- **Reference:** leave blank (new discovery).
- **Supporting files:** use the phase and time plots in figures/. Check that they are magnitude plots, brightest at the top.

---

Generated 2026-11-10T03:18:53+00:00 by tools/vsx-pack. Check every value against the plots before submitting.

| Field | Value to enter | How it was measured |
|---|---|---|
| Primary name | **2MASS J20553106+6044328** | supplied |
| Other names | TIC 352948288; Gaia DR3 2194070544084284032 | supplied |
| Position (J2000.0) | **20 55 31.065 +60 44 32.87** | Gaia DR3 epoch 2016.0 propagated to J2000.0; decimal 313.8794373, 60.742464 |
| Constellation | Cep | from the J2000 position |
| Variability type | **ELL** | supplied |
| Period | **0.341655** d | supplied ephemeris (± 3.93007e-07 d) |
| Epoch (Min I) | **2459839.323** (HJD) | full value HJD 2459839.32277 = BJD_TDB 2459839.32355 |
| Max magnitude | **14.82** r | out-of-eclipse median 14.823, N = 826 (ZTF r, catflags = 0) |
| Min magnitude | **14.86** r | in-eclipse median 14.855, N = 92, |phase| < 0.050; dip 18.3σ |
| Eclipse duration (D) | **leave blank** | smooth ELL double wave; contact duration is not established |
| Discoverer | **Josh Meads** | supplied |
| Supporting file 1 | vsx_phase_plot.png | magnitude-scale phase plots, brightest at top, surveys distinguishable |
| Supporting file 2 | vsx_lightcurve.png | magnitude against time |

## Other bands

- ZTF g: N = 581, Max 15.895, Min I 15.928 (N in eclipse = 71, 7.8σ)
- ZTF r: N = 1345, Max 14.823, Min I 14.855 (N in eclipse = 92, 18.3σ)
- TESS secondary: deepest binned point at phase 0.492, depth 1.86% (detected), Min II ≈ 14.16 TESS

## Data notes

- ZTF: 1926 of 1926 rows kept (catflags == 0, finite errors)
- supplied bjd_tdb agrees with the tool's conversion to a median 0.00 s

## Before you submit

- Run `tools/novelty/novelty.py` on the day of submission and attach nothing from survey websites.
- VSX expects HJD. Enter a plain hyphen for a negative declination.
- If Gaia RUWE is high or a neighbour sits inside the TESS aperture, say so in Remarks: the depths are diluted.







## Census remarks

Gaia DR3 2194070544084284032; RUWE 13.679906; DR3 scatter statistic sqrt(N_G) sigma_F/F = 0.043225834799436307. Observed TESS depths may be diluted; no deblending correction is applied. The TESS CCD-reference barycentric timing was corrected for the target position. ZTF exposure-start UTC times include half-exposure and the Palomar barycentric correction. The HJD value above is the explicit conversion from the supplied BJD_TDB epoch.

Known neighbour: Gaia DR3 2194069822529780608 = VSX Gaia DR3 2194069822529780608, (no classifier class) / VSX ROT, separation 106.86423976920115 arcsec, catalogue period 0.8281309771285198 d. needs 4.09e+03% amplitude (>100%). 

Smooth asymmetric double wave with unequal maxima. ELL is the proposed classification; a low-inclination EW binary remains possible. Leave D blank: a fitted trapezoid width is descriptive and does not establish eclipse contacts. RUWE 13.68 warrants an unresolved-companion disclosure. Difference/per-pixel images exclude all plausible Gaia neighbours within 2 arcmin; the bright source at 258 arcsec has an intrinsic event-deficit upper bound 0.0562%, below the target lower bound 1.516%. 

Live VSX and all required core services answered in the retained dated report. The broad per-catalogue sweep and any disclosed unknown non-core queries are listed in dossier.md; unknown results are not negative results. The package has not been submitted. Observer code: [TO BE ASSIGNED].
