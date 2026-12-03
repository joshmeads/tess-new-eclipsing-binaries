# Amendments and remark suggestions to resolve by hand

Refused by vsx-pack (kept out): 

## 01 2MASS J07210456+0315143 (item 2342)

## Amended 2026-11-10T22:47:28+00:00

Basis: the independent blind verification new-variable-star/verify_round3/REPORT.md (Opus, round 3, 2026-11-10): SURVIVES WITH CAVEATS, novelty CLEAN

Enter these in place of the values in the table:

- Min magnitude: 14.45 r. The core of the eclipse (within 0.02 of phase, 44 points) has median 14.449, and the fitted minimum is 14.45; the table's 14.44 is the median over a wider window.
- Period error: 0.0000012 d (the joint TESS and ZTF timing fit, scaled for the timing scatter). An earlier figure of 2.6e-7 d was about five times too small, given the eclipse-timing variations.

For the Remarks field:

- Secondary minimum at phase 0.50, about 0.01 mag deep in ZTF r.
- The G 15.47 star 7.4 arcsec away (2MASS J07210407+0315156) is blended with the target in TESS, so TESS depths are diluted; its own ZTF light curve is flat. The ZTF magnitudes here are of the resolved target.
- Eclipse-timing variations of up to about 20 minutes either way around the linear ephemeris (sector 33 and three ZTF seasons); cause not established.

## 02 2MASS J07192692+0115042 (item 2335)

## Amended 2026-11-10T22:47:37+00:00

Basis: the independent blind verification new-variable-star/verify_round3/REPORT.md (Opus, round 3, 2026-11-10): SURVIVES WITH CAVEATS, novelty CLEAN

Enter these in place of the values in the table:

- Eclipse duration D: 7 (% of P). Sectors 33 and 87 give 6.9 and 7.4; the table's 8 is from sector 7 alone, whose 30-minute cadence widens the eclipse.

For the Remarks field:

- Secondary minimum (Min II) of equal depth at phase 0.455: an eccentric orbit. A period of 4.0204 d is excluded.
- A 0.17 d variable 26.6 arcsec away (ATO J109.8653+01.2578) contaminates the TESS photometry; the ZTF photometry is unaffected.
- Gaia RUWE 3.59: a close companion within about 1 arcsec is likely, so the eclipse depths may be diluted.

## 03 2MASS J19162698+4502337 (item 7891)

(none)

## 04 2MASS J19005500+2912008 (item 28239)

(none)

## 05 2MASS J21204421+3412510 (item 79663)

(none)

## 06 2MASS J21514303+3720596 (item 77955)

(none)

## 07 2MASS J19535163+0305124 (item 59590)

(none)

## 08 2MASS J21194514+3453383 (item 81927)

(none)

## 09 2MASS J18565824+4257064 (item 17543)

(none)

## 10 2MASS J07262689+0127358 (item 2413)

(none)

## 11 2MASS J19235637+4606470 (item 107887)

(none)

## 12 2MASS J19122028+4451325 (item 15275)

(none)

## 13 2MASS J18541345+2813221 (item 46187)

(none)

## 14 2MASS J19312309+5028467 (item 106708)

(none)

## 15 2MASS J19265647+5056502 (item 102434)

(none)

## 16 2MASS J19355940+3101452 (item 40735)

(none)

## 17 2MASS J19453645+5427301 (item 122175)

(none)

## 18 2MASS J19130534+3351426 (item 171919)

- VERIFIER (2026-11-12, round 4): the primary is identified from TESS, not ZTF. In the TESScut photometry at the final ephemeris, the epoch family is deeper by 5.5σ in S41 (20.5 ± 0.6% against 16.9 ± 0.3%) and by 3.9σ in S54 (19.7 ± 0.7% against 16.9 ± 0.3%). **Put this in the VSX Remarks**, for example: "Min I identified from TESS S41/S54 (alternate eclipses differ at 5.5 and 3.9 sigma); ZTF too sparse at phase 0.5 to check." Evidence: `new-variable-star/verify_round4/item_171919.md`.

## 19 2MASS J20172403+5145190 (item 271391)

- VERIFIER (2026-11-12, round 4): **D measured by hand: enter D = 8 (% of P).** The S55 TGLC file is not on S3, so the package had no TESS fold. vsx-pack's own trapezoid fit (`vsx_pack.fit_duration`, via `new-variable-star/verify_round4/scripts/duration.py`) on the MAST S55 TGLC light curve at this ephemeris gives first-to-last contact 7.56 ± 0.05% of P (half-depth width 5.1%; depth 17%).

## 20 2MASS J21122558+6258069 (item 286248)

(none)

## 21 2MASS J20215847+6040535 (item 287774)

- VERIFIER (2026-11-12, round 4): **2.2″ pair: the target owns the eclipses.** The companion Gaia DR3 2236806739990693760 (G 15.55) sits 2.2″ ENE, and TESS pixels cannot separate the two. Evidence for the target:

TGLC's alternate eclipse depths appear to swap between S15 and S24; **that is a deblending artefact of the pair**. The raw cutout and ZTF agree on which eclipse is deeper (Min I). **Put in the VSX Remarks**, for example: "2.2 arcsec companion Gaia DR3 2236806739990693760; eclipses on this star (ZTF centroid, Gaia DR3 scatter); depths diluted." The J2000 position has no proper-motion correction, because Gaia DR3 gives a two-parameter solution; say so too. Evidence: `new-variable-star/verify_round4/item_287774.md`.

## 22 2MASS J20163403+5605586 (item 128658)

- VERIFIER (2026-11-12, round 4): Gaia DR3 RUWE 5.1 and ipd_frac_multi_peak 42 point to an unresolved companion, so **the depths may be diluted; say so in Remarks.** The eclipses are total (flat-bottomed) in TESS. Evidence: `new-variable-star/verify_round4/item_128658.md`.

## 23 2MASS J07382568+0600582 (item 322657)

- VERIFIER (2026-11-12, round 4): **the orbit is 2P = 2.2896 d, resolved by ZTF.** The two eclipses are near-equal (Min II about 85% of Min I), and TESS S7 alone could not separate P from 2P. In ZTF the odd (Min I) eclipses are 18% deeper than the even ones (8.1σ formal, 6.1σ in a bootstrap over nights), and there is no secondary at half of 1.1448 d. **Put in the VSX Remarks**, for example: "Near-equal eclipses; 2P orbit from ZTF depth alternation (Min I 18% deeper)." Evidence: `new-variable-star/verify_round4/item_322657.md`.

- VERIFIER (2026-11-12, round 4): **bright neighbour 11.4″ away** (Gaia DR3 3138833125794467200, G 12.82, 2.3 mag brighter), inside the TESS aperture. A 1% variation of it could mimic the TESS pixel signal, and the pixel fit prefers the target by only Δχ² 155. **ZTF resolves the pair and places the eclipses on the target**: 0.22-mag eclipses on the target's own ZTF objects (74σ per point in r), which a 1% variable 11″ away cannot produce. TESS depths are diluted by that star. **Mention in the VSX Remarks**, for example: "TESS aperture includes a G=12.8 star 11 arcsec away; eclipses localised on this star by ZTF."

## 24 2MASS J23083303+4923119 (census 1990894436088128768)

Verdict: **SURVIVES** (census/review/fable_verify/REVIEW.md). **Submit this star first**, after VSX approves the first submission. The values below override the generated text for Remarks, the Revision comment and References.

- **Remarks:** TESS FFI and ZTF g, r photometry. Eclipse lasts 3.2 h. Possible shallow secondary eclipse at phase 0.50 (about 0.3% in TESS). TESS depth is diluted by neighbours. Listed without period or type among the unvetted candidates of Kostov et al. 2025 (ApJS 279, 50, table 2).

remarks.txt: Gaia DR3 1990894436088128768; RUWE 0.9906873; DR3 scatter statistic sqrt(N_G) sigma_F/F = 0.004556456079567795. Observed TESS depths may be diluted; no deblending correction is applied. The TESS CCD-reference barycentric timing was corrected for the target position. ZTF exposure-start UTC times include half-exposure and the Palomar barycentric correction. The HJD value above is the explicit conversion from the supplied BJD_TDB epoch.

Known neighbour: Gaia DR3 1990897391025624832 = VSX Gaia DR3 1990897391025624832, SOLAR_LIKE / VSX ROT, separation 47.625523284394134 arcsec, catalogue period None d. needs 31.4%, class SOLAR_LIKE / VSX ROT has catalogued range 3.6%. 

SIMBAD neighbour: TYC 3631-1312-1, type SB*, separation 88.97 arcsec. Its Gaia counterpart is compared in the all-Gaia localization evidence in dossier.md. 

This target is TIC 252698247 in Kostov et al. (2025), table 2: an unvetted candidate without a published period. The lead explicitly treats table 2 as disclosed, not a prior vetted EB identification; it is not claimed absent from that table. The exact-source ZTF neighbour fold is flat at the target ephemeris. Bright sources at 220 and 566 arcsec have intrinsic event-deficit upper bounds 0.0307% and 0.0321%, below the target lower bound 1.9485%. The localized target component and the unrelated expanded-scene feature are retained separately. The SIMBAD SB* neighbour TYC 3631-1312-1 matches Gaia DR3 1990894466150044160 (G=11.68); its difference/power centroid offsets are 39.9/20.1 sigma. Adopted P/T0 and uncertainties come from the joint TESS+ZTF eclipse fit, with fitted covariance propagated (correlation 0.40). Independent confirmation is the retained ZTF-only-period/TESS-only-epoch solution and its phase-aligned ground folds; joint-fit alignment is not claimed as an independent test. 

Live VSX and all required core services answered in the retained dated report. The broad per-catalogue sweep and any disclosed unknown non-core queries are listed in dossier.md; unknown results are not negative results. The package has not been submitted. Observer code: [TO BE ASSIGNED].

## 25 2MASS J20553106+6044328 (census 2194070544084284032)

Verdict: **SURVIVES WITH CAVEATS** (census/review/fable_verify/REVIEW.md). **Submit this star second.** The values below override the generated text for Max, Type, Remarks, the Revision comment and References.

- **Remarks:** TESS FFI and ZTF g, r photometry. Double wave with unequal minima (Min II 14.84 r) and variable unequal maxima. No eclipses resolved; may be a low-inclination EW. Gaia DR3 RUWE = 13.7: probable unresolved companion, so the amplitude is likely diluted.

remarks.txt: Gaia DR3 2194070544084284032; RUWE 13.679906; DR3 scatter statistic sqrt(N_G) sigma_F/F = 0.043225834799436307. Observed TESS depths may be diluted; no deblending correction is applied. The TESS CCD-reference barycentric timing was corrected for the target position. ZTF exposure-start UTC times include half-exposure and the Palomar barycentric correction. The HJD value above is the explicit conversion from the supplied BJD_TDB epoch.

Known neighbour: Gaia DR3 2194069822529780608 = VSX Gaia DR3 2194069822529780608, (no classifier class) / VSX ROT, separation 106.86423976920115 arcsec, catalogue period 0.8281309771285198 d. needs 4.09e+03% amplitude (>100%). 

Smooth asymmetric double wave with unequal maxima. ELL is the proposed classification; a low-inclination EW binary remains possible. Leave D blank: a fitted trapezoid width is descriptive and does not establish eclipse contacts. RUWE 13.68 warrants an unresolved-companion disclosure. Difference/per-pixel images exclude all plausible Gaia neighbours within 2 arcmin; the bright source at 258 arcsec has an intrinsic event-deficit upper bound 0.0562%, below the target lower bound 1.516%. 

Live VSX and all required core services answered in the retained dated report. The broad per-catalogue sweep and any disclosed unknown non-core queries are listed in dossier.md; unknown results are not negative results. The package has not been submitted. Observer code: [TO BE ASSIGNED].

submission_overrides: {"duration_percent": null, "reason": "ELL smooth modulation; fitted trapezoid is descriptive only"}

