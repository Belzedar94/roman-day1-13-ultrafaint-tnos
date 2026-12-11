# 13 Brand-New Ultra-Faint Outer Solar System Objects in NASA Roman Day-1 Program 1083 (`NMSR01–NMSR13`)

**Author:** David Jiménez Alba (`@noemascope`, GitHub: `Belzedar94`)  
**Date:** 2026-12-11  
**Zenodo DOI:** `10.5281/zenodo.25092086` (<https://doi.org/10.5281/zenodo.25092086>)  
**Skydex PR:** <https://github.com/macrogrants/skydex/pull/362>  
**Dataset:** NASA Nancy Grace Roman Space Telescope — Public Day-1 Commissioning Program 1083, Pass 1 (`s3://stpubdata/roman/public/`, all 18/18 WFI SCAs `wfi01`–`wfi18`, 13.8-hour stare on 2026-09-30 / 2026-10-01 UTC across `F146`, `F106`, and `F158`).

---

## Key Findings

1. **Full 18/18 Focal-Plane Blind Shift-and-Stack Sweep (`0.268 deg²`):**
   - We executed an end-to-end shift-and-stack + 3-band (`F146` -> `F106` -> `F158`) 13.8-hour confirmation sweep across all **18 WFI detectors (`wfi01`–`wfi18`)** on real NASA Roman flight L2 images via Roman Research Nexus.
   - **Flight-background blind Sednoid injection gate (`60–200 AU`):** **`20 / 20` recovered** (`10/10` on `wfi01` + `10/10` on `wfi08`).
   - **External benchmark validation:** Of **46** confirmed multi-band movers (`34 GOLD_3BAND` + `12 SILVER_2BAND`, 0 cross-SCA duplicates), **`33 / 46`** independently recover prior catalogs to **`0.0"–0.1"`** (`26` in `rpinho1/roman-1083-ecl-moving-objects`, `6/7` of Paul Barbaste's MPC-submitted `PBR*` TNOs, and `1` in `roman-ecliptic-stare-asteroids`).

2. **13 Brand-New Ultra-Faint Outer Solar System Objects (`AB = 27.8–28.6`):**
   - **`13 / 46`** confirmed movers have **zero matches** across `rpinho1` (`176` objects / `10,557` detections), all 7 `PBR*` ADES submissions, `roman-ecliptic-stare-asteroids`, all 308 `macrogrants/skydex` findings (including `withdrawn`), L2-projected MPC `Distant.txt` (`9,551` bodies), live `MPChecker`, and `SIMBAD`.
   - All **13 / 13** pass visual and quantitative diffraction-limited PSF verification (`FWHM = 2.74–2.87 px`, `ell = 0.03–0.18`).
   - **8 Tier-A L2-Parallax-Confirmed Trans-Neptunian Objects (`NMSR01–NMSR08`):** Using Roman's own ~1.5 million km L2 orbital motion over 12.4–13.8 h (JPL Horizons target `-211`), the degenerate inner `~8 AU` Centaur branch is rejected at **`3.5σ–7.8σ`** (`Δχ² = +12.3` to `+61.3`), placing all 8 in the Kuiper Belt / outer Solar System (`r_out = 30.1–46.1 AU`, `AB = 27.81–28.31`, indicative diameters ~12–22 km).
   - **2 Tier-B Ultra-Faint Outer-SS `GOLD_3BAND` Movers (`NMSR09–NMSR10`):** Down to `F146 AB = 28.45`, outer branch favored at `2.2σ–2.9σ`.
   - **3 Tier-C Centaur / Ambiguous Movers (`NMSR11–NMSR13`):** Real multi-band movers including two Centaur-favored objects (`NMSR11` high-inclination, `NMSR12` `AB = 28.64`) and one bright 3-band mover (`NMSR13`, `AB = 27.79`) formally unresolved between `7.2 AU` Centaur and `63.2 AU` outer TNO pending curved-track sub-epoch centroiding.

3. **First Full-Focal-Plane Empirical Sednoid Upper Limit in NASA Roman Day-1 Data:**
   - **0 confirmed `r > 60 AU` Sednoids** across all 18/18 WFI SCAs (`0.26815 deg²`) with `20/20` blind `60–200 AU` recovery -> Poisson 95% CL upper limit **`< 11.2 deg⁻²`** down to `F146 AB ~ 28.0`.

---

## Summary Table (`NMSR01–NMSR13`)

| Designation | Pipeline ID | SCA | Tier | `F146` AB | `SNR (W/Y/H)` | `r_out` (AU) | `Δχ²` (`in − out`) | 2σ `r_allow` (AU) | Epochs |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`NMSR01`** | `v4B_full_033` | `wfi12` | Tier A (L2 TNO) | 28.31 | 12.0 / 7.7 / 4.0 | 42.7 | **+61.3** | `[30.4, 95.4]` | 6 |
| **`NMSR02`** | `v4B_full_055` | `wfi18` | Tier A (L2 TNO) | 27.81 | 16.6 / 5.7 / 6.3 | 43.6 | **+57.4** | `[25.4, 95.4]` | 6 |
| **`NMSR03`** | `v4A_020` | `wfi05` | Tier A (L2 TNO) | 27.91 | 19.3 / 6.5 / 7.1 | 39.3 | **+53.1** | `[20.4, 80.4]` | 6 |
| **`NMSR04`** | `v4A_017` | `wfi03` | Tier A (L2 TNO) | 27.92 | 17.8 / 3.7 / 7.6 | 30.1 | **+49.7** | `[30.4, 65.4]` | 5 |
| **`NMSR05`** | `v4B_full_003` | `wfi08` | Tier A (L2 TNO) | 28.11 | 16.6 / 5.2 / 4.4 | 46.1 | **+42.2** | `[15.4, 95.4]` | 5 |
| **`NMSR06`** | `v4A_009` | `wfi01` | Tier A (L2 TNO) | 27.92 | 20.6 / 6.7 / 6.6 | 44.1 | **+41.6** | `[15.4, 55.4]` | 6 |
| **`NMSR07`** | `v4B_full_031` | `wfi11` | Tier A (L2 TNO) | 27.96 | 17.5 / 4.8 / 3.4 | 35.2 | **+25.1** | `[17.4, 85.4]` | 4 |
| **`NMSR08`** | `v4B_full_013` | `wfi09` | Tier A (L2 TNO) | 27.89 | 19.6 / 8.0 / gap | 45.3 | **+12.3** | `[15.4, 95.4]` | 4 |
| **`NMSR09`** | `v4B_full_042` | `wfi13` | Tier B (Outer-SS) | 28.15 | 15.9 / 5.4 / 4.9 | 34.6 | +8.3 | `[12.4, 35.4]` | 6 |
| **`NMSR10`** | `v4A_010` | `wfi01` | Tier B (Outer-SS) | 28.45 | 12.9 / 5.3 / 4.1 | 22.8 | +4.8 | `[11.4, 55.4]` | 5 |
| **`NMSR11`** | `v4A_004` | `wfi01` | Tier C (Centaur) | 28.13 | 17.7 / 5.2 / 2.8 | 38.6 | — | `[8.5, 19.4]` | 5 |
| **`NMSR12`** | `v4B_full_047` | `wfi15` | Tier C (Centaur) | 28.64 | 11.0 / 5.1 / 2.8 | 44.0 | -12.9 | `[7.5, 16.4]` | 5 |
| **`NMSR13`** | `v4A_029` | `wfi07` | Tier C (Ambiguous) | 27.79 | 22.2 / 5.4 / 1.1* | 63.2 | -1.7 | `[4.5, 120.4]` | 3 |

*\*`NMSR13` shows bright 3-band PSF detections (`apSNR = 34.5/24.4/12.6`) with a ~1.07 px midpoint bend hinting at the ~7–15 AU Centaur branch; formally unresolved (`dof = 1`).*

---

## Offline Reproduction

```bash
python3 scripts/reproduce_all_numbers.py
```

Runs 100% offline with zero network calls and verifies all 46 audited movers, `20/20` blind Sednoid injections, `33/46` external benchmark recoveries, `13/46` novel discoveries, astrometry linear fits, and all 13 MPC station `289` ADES PSV files in `data/ades/`.

## Caveats & Follow-up
- All arcs span a single 13.8-hour Roman commissioning visit (one night): no Keplerian orbit (`a, e, q`) is determined; distance constraints come strictly from Roman's L2 orbital parallax assuming bound orbits.
- Follow-up Roman Program 1083 Pass 2 (or deep ground/space epochs) is required to link multi-night orbits and confirm official MPC provisional designations.

## Credits
Public NASA Nancy Grace Roman Space Telescope WFI Day-1 commissioning data (MAST / AWS Open Data `s3://stpubdata/roman/public/`, Program 1083 Pass 1), JPL Horizons (`-211`), ESA Gaia DR3, Minor Planet Center.
