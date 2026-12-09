# Change log: MDIT 2026 Datathon finals

All changes are wording only. No data, calculations, models or methods were changed. Hashes of data/processed/ are unchanged.

Checks run on 10 Dec 2026 on the branch `finals-wording-notes`:
- `pytest`: 33 passed, before and after.
- SHA-256 of all 23 files in `data/processed/`: identical before and after.
- Every numeric value in `config/settlement_types.yaml`, `config/costs.yaml` and `config/facts.yaml`: identical.
- Text snapshot of every page, before and after: no number removed or changed. The only numbers added are those quoted in the new notes, and each is read from existing files: 786, 1,180 and 33% from `schools_validation.csv`, already shown on Schools and Method; 144 from the break-even in `costs.yaml`, already shown on Method. Dates come from the existing MOE source label (June 2022).
- Key figures unchanged:
  - Types A + E "about 8 in 10" (81.9%) nationally and "about 7 in 10" (67.3%) in Sarawak.
  - Reference cost RM0.44bn.
  - Kanowit: need rank 1, 61.8% of households online.
  - Budget planner at the default RM131.5m: 11 districts fully funded, an estimated 32,483 people reached.

| # | Date | Page / section | Before | After | Type | Reason |
|---|------|----------------|--------|-------|------|--------|
| 1 | 10 Dec 2026 | Overview, "Start here" finding 2 | "…appear servable through existing networks (take-up support or home broadband over the mobile network, FWA)…" | "…appear servable through existing networks (types A + E: network nearby + good mobile signal: take-up support or home broadband over the mobile network, FWA)…" | Wording | Jury feedback |
| 2 | 10 Dec 2026 | Overview, "Start here" box | (no note) | Added: "Finding 2: Caution: this share is probably too high. Our 2 km school check flags 786 schools as having no fixed broadband nearby, about 33% fewer than the 1,180 schools without fibre that Parliament (Hansard) lists. A network within 2 km does not guarantee the village itself is connected." | Wording | Jury feedback |
| 3 | 10 Dec 2026 | Overview, "What would close the gap" tab title | "About 8 in 10 rural settlements nationally could be served through existing networks; ~783 need new infrastructure" | "…could be served through existing networks (types A + E); ~783 need new infrastructure" | Wording | Jury feedback |
| 4 | 10 Dec 2026 | Overview, settlements bar label | "about 8 in 10 servable through existing networks (A + E, proxy-based)" | "about 8 in 10 servable through existing networks (types A + E: network nearby + good mobile signal; proxy-based)" | Wording | Jury feedback |
| 5 | 10 Dec 2026 | Overview, under the settlements bar | (no note) | Added the same caution note as row 2 | Wording | Jury feedback |
| 6 | 10 Dec 2026 | Overview, settlement-type table, type C cost cell | "not costed (no public cost source)" | "Not costed yet: we don't have a reliable Malaysian small-cell price." | Wording | Jury feedback |
| 7 | 10 Dec 2026 | Overview, caption under the settlement-type table ("More detail") | (no note) | Added: "School list: MOE, June 2022. Some schools may have opened, closed or changed since then (about 4.5-year gap)." and "Village size is estimated by splitting the district's offline rural households equally across its rural schools (a district average). Real villages vary, so some may fall on the other side of the 144 unconnected-household tower break-even (Residential satellite plan)." | Wording | Jury feedback |
| 8 | 10 Dec 2026 | Overview and Method, "How settlements are grouped" flow, question 2 (tower break-even) | "Enough homes for a tower to cost less than satellite dishes over five years (cost screen)." | "…(cost screen). Homes per village are a district average, so a village near this line could fall on either side." | Wording | Jury feedback |
| 9 | 10 Dec 2026 | Sarawak map, view help text | "The Need score view is lighter. Phones start on the Need score view." | "The Need score blocks view is lighter. Phones start on the Need score blocks view." | Wording | Typo/label |
| 10 | 10 Dec 2026 | Sarawak map, 3D terrain legend | (no note) | Added the school-list note (as in row 7) under the legend | Wording | Jury feedback |
| 11 | 10 Dec 2026 | Sarawak map, settlement tooltip, road line | "Road: near (0.3 km to nearest mapped road)" | "Straight-line distance to road: 0.3 km (near; not along roads)" | Wording | Jury feedback |
| 12 | 10 Dec 2026 | Sarawak map, settlement tooltip, people line | "Estimated people without home internet (district average): N" | "People without home internet: N · Est. (district average)" | Wording | Jury feedback |
| 13 | 10 Dec 2026 | Sarawak map, settlement tooltip, type C cost | "Five-year cost (estimate): not costed (no public cost source)" | "Five-year cost (estimate): not costed yet (no reliable Malaysian small-cell price)" | Wording | Jury feedback |
| 14 | 10 Dec 2026 | Sarawak map, caption under the terrain map | "Hover a dot for its type, …, road distance, …" | "…, straight-line distance to road, …". Added the school-list note, the village-size note (row 7) and "Road distance: Measured in a straight line, not along roads. Rivers and terrain are not counted, so real travel is usually longer." | Wording | Jury feedback |
| 15 | 10 Dec 2026 | Sarawak map, Table view: "A + E (%)" column help, CSV notes, caption | "(types A + E: take-up support or home broadband over the mobile network), proxy-based estimate" | "(types A + E: network nearby + good mobile signal: …), proxy-based estimate, probably too high". The caution note (row 2) was added to the CSV notes and the caption. | Wording | Jury feedback |
| 16 | 10 Dec 2026 | District profile, "What to do" box, type cards | People label "people offline (est.)"; type C cost "not costed (no public cost source)" | "people offline (est., district average)"; type C: "Not costed yet: we don't have a reliable Malaysian small-cell price." | Wording | Jury feedback |
| 17 | 10 Dec 2026 | District profile, Settlements tab, title | "…could use existing networks (types A and E)" | "…could use existing networks (types A + E)" | Wording | Typo/label |
| 18 | 10 Dec 2026 | District profile, Settlements tab, table | Column "Road (km)", help "Straight-line distance to the nearest motorable OpenStreetMap road." | Column "Straight-line distance to road (km)" (display label only); the help adds the straight-line note (row 14) | Wording | Jury feedback |
| 19 | 10 Dec 2026 | District profile, Settlements tab, note under the table, School column help and caption | "People offline are a district average per settlement (households split equally across rural schools); real villages vary." / "(MOE school list, June 2022)." | The village-size note (row 7); the school-list note; the caution note (row 2); the straight-line road note | Wording | Jury feedback |
| 20 | 10 Dec 2026 | District profile, CSV downloads (settlements table, action plan) | "road: straight-line km to the nearest motorable OSM road." | Adds "not along roads (rivers and terrain not counted, so real travel is usually longer)". The village-size note replaces the old district-average note. The settlements CSV header follows row 18. | Wording | Jury feedback |
| 21 | 10 Dec 2026 | District profile, Reference cost tab, caption | (no note) | Added the village-size note (row 7) beside the tower rule | Wording | Jury feedback |
| 22 | 10 Dec 2026 | District profile and Method, footer | "MOE school list (Jun 2022)" | "MOE school list (June 2022)" | Wording | Typo/label |
| 23 | 10 Dec 2026 | Where to invest, budget planner caption | "…(types B, C, D and E). Small villages (C) would likely cost less with small cells or community Wi-Fi, which have no public price." | "…(types B, C, D and E). Type C villages use tower/satellite costs as a stand-in, so this is an upper estimate. Small cells would likely be cheaper, but have no reliable Malaysian price yet." (merged with the existing caption) | Wording | Jury feedback |
| 24 | 10 Dec 2026 | Where to invest, caption under the ranks table | "Beneficiaries rank range: …" | "People-reached-per-RM1m rank range: …" | Wording | Typo/label |
| 25 | 10 Dec 2026 | Method, section 4, unit-cost table | "RM1,600 / RM220 , RM129" | "RM1,600 / RM220 (Lite RM129)" | Wording | Typo/label |
| 26 | 10 Dec 2026 | Method, section 5, bullets and inputs | (no notes) | Added the school-list note; the village-size note after "Demand"; after "Road distance": "Shown as Straight-line distance to road (km): Measured in a straight line, not along roads. Rivers and terrain are not counted, so real travel is usually longer." | Wording | Jury feedback |
| 27 | 10 Dec 2026 | Method, section 5, settlement-type table, type C cost | "not costed (no public cost source)" | "Not costed yet: we don't have a reliable Malaysian small-cell price." | Wording | Jury feedback |
| 28 | 10 Dec 2026 | Method, "What this cannot tell you" | "Road distance is straight-line and depends on how complete OpenStreetMap is in rural Borneo; rivers are not counted." | "Road distance is straight-line, not along roads, and depends on how complete OpenStreetMap is in rural Borneo; rivers and terrain are not counted, so real travel is usually longer." | Wording | Jury feedback |
| 29 | 10 Dec 2026 | Method, section 7 Limitations | "Simple settlement model: households assumed equal across a district's rural schools." / "Take-up proxy may be too generous: … so the main cost is likely understated." | Adds the village-size note and a new "School list age" bullet; the take-up bullet now reads "… so the share servable through existing networks (types A + E) is probably too high and the main cost is likely understated." | Wording | Jury feedback |
| 30 | 10 Dec 2026 | Every page, footer (config/app.yaml, text field) | "Last updated 27 Nov 2026" | "Last updated 10 Dec 2026" | Wording | Typo/label |
| 31 | 10 Dec 2026 | Method, section 5, settlement-type rules table, type D (text field in config/settlement_types.yaml; the number 5 is unchanged) | "no fixed network nearby; below break-even; road very far (> 5 km) or steep terrain (>= 15 deg)" | "no fixed network nearby; below break-even; > 5 km straight-line distance to road, or steep terrain (>= 15 deg)" | Wording | Jury feedback |
| 32 | 10 Dec 2026 | Overview and Method, "How settlements are grouped" flow, question 4 (type D) | "Is it more than 5 km from a road, or on steep ground?" | "Is it more than 5 km straight-line distance to a road, or on steep ground?" | Wording | Jury feedback |

## Not changed (planned for after the competition)

- Village size from WorldPop or Meta HRSL population grids, or OpenStreetMap building footprints, instead of splitting households equally across schools.
- State-level calibration of the "network nearby" proxy against the Hansard school counts.
- Type C costs from ASEAN micro-cell (small cell) and community Wi-Fi cost benchmarks.
- Road distance along the OpenStreetMap road network (routing), instead of a straight line.
- The latest MOE school list (the current one is from June 2022).
- A licensing pathway to MCMC and operator infrastructure layers (tower locations, fibre routes).
