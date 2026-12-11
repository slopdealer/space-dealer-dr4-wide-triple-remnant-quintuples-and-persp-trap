# A Gaia DR4 Dark Companion of About 2.1 Solar Masses in a Wide Multiple, Candidate High-Order Multiples, and a Perspective-Acceleration Test (AS-047)

> **Wording revised 9 December 2026.** The title and summary now state what was measured and credit earlier work. Earlier archived versions keep the title they were published under.

**Wide-Triple-Anchored Dark Compact Remnant Gaia DR4 1319279645410447744 (2.13-2.32 M_sun), All-Sky Discovery of Five-Star Hierarchical Quintuples via `nss_multiplicity`, Achromatic Slow Dippers, and the Perspective-Acceleration Fake-Planet Trap on Gaia-ASOI-02222**

- **Author:** Sean Russell (Space Dealer, Slop Dealer Research Institute, Perth, WA, Australia)
- **Full Paper:** https://slopdealer.com/research/papers/as-047/
- **Verification:** Run `python verify_as047.py` to independently reproduce all core claims live against ESA Gaia DR4/DR3 TAP and SIMBAD CfA TAP.

---

> **Correction notice (9 December 2026).** 2 cross-references to earlier studies are added. See the [notice at the end of this file](#correction-notice-9-december-2026) and `tables/prior_identifications_20261209.csv`. The text, tables and figures of this release are otherwise unchanged. Archived versions before 1.1.0 predate this notice.

> **Catalogue audit notice (11 December 2026).** 1 object gets a correction or a credit to earlier catalogue entries, with its status unchanged. See the [notice in this file](#catalogue-audit-notice-11-december-2026) and `tables/catalogue_audit_20261211.csv`. The archived versions before this one predate the notice.

## Executive Summary

This archive packages four independently audited all-sky Gaia DR4 discovery and pipeline-vetting tracks, enforcing zero overlap against the Space Dealer AS-001 through AS-046 registry and `gaiadr4.bh_two_body_orbit`, plus explicit positive controls and documented killed leads:

1. **Track 1 (Headline Discovery): Wide-Triple-Anchored Dark Compact Remnant `Gaia DR4 1319279645410447616 + 1319279645410447744`**
   - **Coordinates (ICRS, Corona Borealis, b = +45.6 deg):** `RA = 243.86838 deg`, `Dec = +30.91788 deg` (`SIMBAD 30"` empty, zero DR3 NSS, zero `bh_two_body_orbit`, zero arXiv hits).
   - **Independent Astrometric Reality Proof (`1.58 mas/yr` DR3-to-DR4 Proper-Motion Snap):** In Gaia DR3, the unmodeled `P = 1,715.71 +/- 65.06 d`, `e = 0.489`, `a0 = 2.075 +/- 0.083 mas` (`24.9 sigma`, `eff = 0.323`, `n_al = 879/934`, `flags = 0`) dark-companion orbit displaced Component B's single-star proper motion to `(+0.625, +2.934) mas/yr`, hiding the pair from DR3 wide-binary catalogs. Subtracting the DR4 `Orbital` model snaps B's barycentric proper motion (`-0.599, +1.907 mas/yr`) by `1.58 mas/yr` directly onto its `6.912"` (`10,168 AU`) solar-type neighbor `1319279645410447616` (`-0.665, +2.023 mas/yr`; `Delta_pm = 0.133 mas/yr`, `Delta_v_tan = 0.93 km/s`, bound to `v_esc ~ 0.9 km/s`).
   - **Quadruple Coeval Anchor (`P_chance = 1.29e-5` astrometry alone; `< 1e-6` with chemistry):** Component A (`G = 14.29`, `plx = 0.6797 +/- 0.0101 mas`, `SNR = 67.4`, `d = 1,471 +/- 22 pc`, `RV = -28.32 km/s`) matches Component B in parallax (`0.6463 +/- 0.0441 mas`, `0.74 sigma`), metallicity (`[M/H] = -0.211` vs `-0.202`, `Delta = 0.009 dex`), extinction (`Ag = 0.109` vs `0.130`), and FLAME age (`7.23` vs `6.84 Gyr`). Component A also carries a `5.97 sigma` `JerkColour` acceleration (`0.0416 mas/yr^2`, `50,000x` above B's tidal pull), establishing a `7.0 Gyr` coeval quadruple `((Aa+Ab)+(Ba+Bb))`.
   - **Anchored Dynamical Mass (`2.13-2.32 M_sun`):** Anchoring `a0 = 2.075 mas` to Component A's `SNR = 67.4` distance (`a0 = 3.052 +/- 0.131 AU`, `AMF = 1.289 +/- 0.193 M_sun`) yields **`m_Bb = 2.27-2.32 M_sun`** for `m_Ba = 0.742-0.787 M_sun` (`nss_masses` Bayesian posterior `2.134 [1.866, 2.466] M_sun`; even at DR3 parallax `0.749 mas`, `m_Bb = 1.88-1.92 M_sun`). Pan-STARRS1 photometry (`g = 17.350, r = 16.804, i = 16.592, z = 16.505, y = 16.462`; `g-r = +0.546`, `M_G0 = +5.98`, flat 66-month light curve) confirms a clean K0V main-sequence dwarf, ruling out any single or equal-mass binary main-sequence companion by `> 5x` in flux. The dark companion sits directly at the neutron-star TOV limit / lower-mass-gap boundary (requiring an ultra-low `< 1-2 km/s` natal kick to preserve the `10,168 AU` outer binary) or represents a rare double massive ONe white dwarf.
   - **Additional DR4 Giant `AstroSpectroSB1` Candidates & RUWE Null-Wobble Veto:** Four new DR4 `AstroSpectroSB1` giant dark-companion candidates (`5934672358137680000`, `2053851509832599424`, `5310707515143504384`, and `P > T_obs` `5369309453349923456`; `m2 = 1.91-2.62 M_sun`, DR3-to-DR4 parallax verified; luminous-giant inner MS+MS triple alternative noted). Detached high-`f(M)` `SB1` candidates `4035346388558327680` (`m2 >= 2.98 M_sun`) and `5332434930069524992` (`m2 >= 3.08 M_sun`) are explicitly refuted as dark black holes by their `RUWE = 1.09` and `1.00` against predicted dark wobbles of `1.71 mas` and `0.80 mas`.

2. **Track 2: Exhaustive All-Sky `nss_multiplicity` High-Order Multiples Census (`16,527` Triples -> `47` Bound `N >= 5` Cores)**
   - **500-Quasar CRF Null Control:** `0 / 500` hits in `nss_two_body_orbit` and `0 / 500` hits in `nss_multiple_orbits`.
   - **Blind Positive Control:** Recovers `SDSS J023012.18-010106.8` (Pinho 2026) at Rank 7, adding an independent `ap_xp` chemical-tagging proof (`[M/H] = +0.343` vs `+0.342`, `0.001 dex`).
   - **Four Clean, Uncatalogued (`WDS = NONE`, Non-Overlapping Periods) 5-Star Hierarchical Quintuples:**
     - `CD-37 7471` (`3463340754232577152 + 3463340754231659264`, `d = 158.8 pc`, `sep = 2.20"`, `P_chance = 2.80e-7`)
     - `Gaia DR4 2561692802287359616 + 2561692806582726912` (`SIMBAD = NONE`, `d = 110.9 pc`, `sep = 3.54"`, `P_chance = 7.24e-7`; eccentric `2:1` harmonic properly downgraded on Node A)
     - `Gaia DR4 1619285894174180736 + 1619285894174180864` (`SIMBAD = NONE`, `d = 74.0 pc`, all-new DR4 nearby all-M-dwarf quintuple, `sep = 2.24"`, `P_chance = 2.90e-7`)
     - `UCAC4 522-045436` (`652193502613145216 + 652193502614806272`, `d = 92.1 pc`, `sep = 1.88"`, `P_chance = 2.04e-7`, `[M/H] = +0.708` vs `+0.688`)
   - **Outer-Shell Septuple/Octuple Null Result:** `0 / 35` non-cluster cores have bound comoving outer companions in `5"-120"`. Also documents `WDS 21179+2630 B` (`1847647479943626752`) showing 4 uncatalogued `+0.13 mag` eclipse-like dips in 66-month photometry, plus `1:1` wing cross-talk caution on `TYC 6600-63-1`.

3. **Track 3: Perspective-Acceleration Fake-Planet Trap on `Gaia-ASOI-02222` (`EGGR 199`)**
   - Audits all `N = 46` high-proper-motion (`mu > 500 mas/yr`, `plx > 20 mas`, `P > 800 d`) `Orbital` solutions in Gaia DR4.
   - `RV PRESENT` stars match isotropic random orientation (`1/37 = 2.7%` vs `2.9%` expected). Among `RV = NULL` stars (`N = 9`), the single extreme halo white dwarf `EGGR 199` (`1711005951573009792`, `Gaia-ASOI-02222`, `mu = 3,612.6 mas/yr`, `v_tan = 280 km/s`) yields `i = 89.84 deg` (`0.16 deg` from 1D linear motion), `Omega = 154.97 deg` vs `PA_pm = 156.56 deg` (`Delta_PA = 1.59 deg`), `omega = 180.42 deg`, `P = 1,895.6 d` (`94.4%` baseline), `eff = 0.157` (joint probability `4.9e-5`), showing the acceleration is aligned with the proper motion, as perspective acceleration would be, though the amplitude would need a radial velocity of about 650 to 900 km/s, so the `2.5 M_Jup` planet claim is questioned, not refuted. Clean null control in `nss_acceleration_astro` (`0/30` at `Delta_PA < 5 deg` for `RV = NULL`).

4. **Track 4: High-`f(M)` Ellipsoidal Locks and Achromatic Slow Dippers**
   - Six uncatalogued `P/2`-locked high-`f(M)` ellipsoidal binaries (`R^2 = 0.83-0.97`, zero SIMBAD/VSX/DR3 vari/arXiv hits).
   - Two uncatalogued high-latitude slow near-achromatic dippers (`6425134048180444672` and `6728764699590514176`, absent from `nss_two_body_orbit`) plus Lupus/Sco-Cen YSO occultation dipper `6035116387398030592` (`G = 12.66`, `d = 193 pc`), after removing three Algol EBs (`473983524115585280`, `4172490432340536704`, `4266149787776840960`) and `ASTEP V-1451` (`5822261072394880384`).

---

## Archive Contents

- `verify_as047.py` - Standalone live ESA Gaia DR4/DR3 TAP + SIMBAD verification script
- `tables/track1_dark_compact_remnants.csv` - Track 1 compact remnants and RUWE-vetoed SB1 impostors
- `tables/track2_hierarchical_quintuples.csv` - Track 2 uncatalogued 5-star quintuples, blind control, and caveated systems
- `tables/track3_perspective_accel_audit.csv` - Track 3 perspective-acceleration audit (`EGGR 199` kill + control)
- `tables/track4_ellipsoidal_and_dippers.csv` - Track 4 ellipsoidal locks and slow achromatic dippers
- `figures/` - Diagnostic figures for all four tracks
- `.zenodo.json`, `CITATION.cff`, `LICENSE`, `manifest.json`

![Track 1: Proper-Motion Snap and Anchored Mass](figures/fig1_1319279645410447744_pm_snap_and_mass.png)
![Track 3: EGGR 199 Perspective-Acceleration Kill](figures/fig2_eggr199_perspective_accel_kill.png)

## Correction notice (9 December 2026)

2 objects presented in this study were also reported in an earlier study of this programme. The text, tables and figures of this release are otherwise unchanged from the original publication. Machine-readable copy: `tables/prior_identifications_20261209.csv`. The corrected object catalogue is at https://slopdealer.com/research/catalog/.

Objects also reported in an earlier study of this programme:

- `1319279645410447744`: first reported in AS-006 (https://slopdealer.com/research/papers/as-006/).
- `1711005951573009792`: first reported in AS-012 (https://slopdealer.com/research/papers/as-012/).

## Catalogue audit notice (11 December 2026)

Every published object was checked again against SIMBAD, the Gaia DR3 variability, classification and orbit tables, AAVSO VSX, ASAS-SN, the ZTF and ATLAS variable catalogues, the Multiple Star Catalog, the Washington Double Star Catalog, SB9, Milliquas, the Kepler and TESS eclipsing-binary catalogues, a position sweep of recent VizieR catalogues and Zenodo. 1 object gets a correction or a credit to earlier catalogue entries, with its status unchanged.

Machine-readable copy: `tables/catalogue_audit_20261211.csv`. The corrected object catalogue is at https://slopdealer.com/research/catalog/.

| Gaia DR4 source ID | Name in this study | Status | What the catalogues show |
| --- | --- | --- | --- |
| `2561692802287359616` | Gaia DR4 2561692802287359616 | Not in the site catalogue | Listed in AAVSO VSX as a rotational variable. The multiplicity result is unaffected. |

## Acknowledgements

This work uses public data from the European Space Agency mission Gaia, processed by the Gaia Data Processing and Analysis Consortium (DPAC); the SIMBAD database and the VizieR catalogue service, operated at CDS, Strasbourg; the AAVSO International Variable Star Index (VSX); the Pan-STARRS1 surveys; the Sloan Digital Sky Survey. Earlier designations and papers for individual objects are credited in the tables and notes above.
