# Community grounds kit — handover brief for Gemini

**Date:** 2026-12-03
**Authoring agent:** Grok (this machine), contracted civics work in `<workspace>/poiesis`
**Current kit seal:** `community-grounds-kit-20261203-i.q42`
**SHA-256:** `79ffab9a3eb0168b79365513d68236e80cae0229247d4f0b1cfcf348cce15ca2`
**Quins:** 1671 (kit bundle); daemon graph ~4067 after sample artefact ingest
**Copy:** `<workspace>/poiesis\community-grounds-kit\dist\community-grounds-kit.q42`

This brief is so Gemini can incorporate the work, or issue further instructions, without redoing CAD, without inventing process recipes, and without collapsing **civics** (people’s activities) into **civic** (government-owned buildings).

---

## 1. What this project is

Playable camp-to-space world on the QualiaDB visitor stack. The civics/grounds work is the core: infrastructure for contributing and starting again at real showgrounds and small-town commons — hot showers, noticeboards, meals, energy, water, work, food, and containerised plant.

The draft website at https://dev.civics.au/ is a **subset**. The kit is the inventory.

Hypothetical upgrades are meant to land on **real places**. Types exist now as `made_world` fiction. A named town/showground upgrade is claimed only after a `civics:Place` record is ingested (WGS84, ASGS edition, footprints, interval energy, hazards, steward consent).

Time viewports stream matching `.10d`; do not compile every epoch into wasm:

| Viewport | Epoch | Shows |
|---|---|---|
| palaeo | ~10kya | Country, watercourse, grassland. Biosphere, not this kit |
| pastoral | ~1926 | Timber rails, windpump, unsealed oval |
| recent | ~2016 | Diesel/grid spur, sheds, limited ablutions |
| present | 2026 | As-found place |
| nearFuture | ~2031 | Hypothetical upgrades on the same real place |

---

## 2. Hard constraints (do not violate)

Visitor stack only: **VibeScript, N3, Turtle, Q42, HMC, .10d, .emf**. No authored JS. No JSON as visitor output. Assets stream as Enhancement HTTP Range. Wasm is a lean host/player; **do not compile world assets into wasm**.

- Do **not** commit unless asked.
- Do **not** kill Synth MCP or `world_server` on **8800**.
- Do **not** rebuild `synth` target or world-host wasm.
- Do **not** overwrite Roadster / spaceman.
- Dual-asset lock: no Tesla / SpaceX / Elon / ISS / NASA trademarks in DIDs.
- Peace-infrastructure: do **not** write in QualiaDB / Webizen trees unless asked. Grounds models live in **poiesis**.
- Produce: `synth__synth_produce_present`, `quality_profile=production16`, `domain=made_world`, `fiction=true`, unique dated export dirs.
- Product: Webizen AI Synth 0.0.41.20, CC-BY-NC-ND-4.0, copyright Timothy Charles Holborn.
- Play URL (do not take down): `http://127.0.0.1:8800/native.html?ewm=1`

**Civics, not civic.** Government does not own the people. `made:CivicsFacility` is the class. `civics:CivicAsset` is government-owned buildings only. Existing slug `community-civic-hall` keeps the historical DID token; the hall is a civics activity space. Do not infer class from DID spelling. Do not rename existing hall paths.

Do **not** invent compliance binaries, wage sermons, or false dichotomies. Do **not** encode moral ontology from prior corrections. Do **not** expand `wagesRemainNecessary` (historical lock in older notes; it is not a STEM factor).

**CAD of plant, not process recipes.** No hydrotreat / H2 / blend temperatures, catalysts, or ratios. No extrusion temperatures, brick mix ratios, or urea chemistry.

Do **not** redo existing embodiments: community hall, commons workshop, bay-scale offgrid solar rack, growing station, mesh mast, market stall, picnic shelter, windpump, timber barn. Bay-scale offgrid rack stays distinct from town-scale PV / battery / switchgear.

---

## 3. What is on disk now (50 slugs)

All under `<workspace>/poiesis\<slug>\` with `source/*.vibe`, `source/actuation.vibe`, `ontology/artefact.n3`, `ontology/shapes.shacl.ttl`, `dist/*.10d`, `dist/artefact.q42`, previews.

LOGIC, N3, XPBD, actuation, and SHACL emit from:

- `<workspace>/poiesis\_civics_asset_logic.py`
- `<workspace>/poiesis\_community_grounds_emit.py` (24 grounds)
- `<workspace>/poiesis\_skid_modules_emit.py` (8 ISO-skid)
- `<workspace>/poiesis\_syn_diesel_emit.py` (10 syn-diesel)
- `<workspace>/poiesis\_ecosystem_loop_emit.py` (8 ecosystem-loop)
- `<workspace>/poiesis\_grounds_ontology_emit.py` (ontology-only regen; does not touch CAD vibes)

Kit ontology:

- `community-grounds-kit/ontology/kit.n3` — classes, properties, kit individuals, STEM factors
- `community-grounds-kit/ontology/shapes.shacl.ttl` — kit-level SHACL
- `community-grounds-kit/ontology/rules.n3` — kit-level N3Logic
- `community-grounds-kit/ontology/kit-bundle.n3` — concatenated for `synth_compile_q42` (**do not hand-edit**; regenerate via `_grounds_ontology_emit.py`)

Prefixes: `civics:` `https://civics.au/ns/grounds#` · `kit:` `urn:qualia:design:community-grounds-kit:` · `made:` `urn:qualia:made:`

### 3.1 Dignity / grounds (24)

ablution, laundry, noticeboard, powered-site-bay, solar-shade-canopy, kitchen, potable-standpipe, pv-farm-row, battery-bank, microgrid-switchgear, sports-lighting-pole, edge-databox, showground-diesel-genset, pastoral-stockyard-rail, orchard-fruit-tree, citrus-tree, market-garden-bed, tomato-trellis-bed, compost-bay, poultry-house-and-run, small-livestock-shelter, project-connect-node (UNICEF Project Connect class, own PV+battery+radio), rainwater-tank-stand, river-pontoon (`substrate` water_surface, `waterRelation` afloat, collision `yield_then_stop`).

### 3.2 ISO skid rack (8)

The 20ft container **on skids is the rack** (like a 19" / datacentre rack). **Not** drawer slides and **not** six sealed single-purpose boxes.

- Envelope: ~6.06 × 2.44 × 2.59 m on 0.16 m skid rails
- **6 bays**, `bayPitchM` **0.90**
- Modules occupy **1 or 2** bays, couple neighbour bays on **BayBus**
- Chassis **end-wall** couples Thermal / DC / AC / Water to the next container
- `mount`: `iso_skid` | `skid_bay`; `fitsFormFactor`: `iso_skid_20`
- `thermalExportKw`: positive = export waste heat; negative = import heat

| Slug | Role | Notes |
|---|---|---|
| skid-iso-20 | form_factor | empty rack |
| skid-mod-compute | 2-bay | thermal +12 |
| skid-mod-battery | 2-bay | thermal −2.4 |
| skid-mod-power-heat | 1-bay | coupler |
| skid-mod-pyrolysis | 2-bay | thermal +38; CAD only |
| skid-mod-water | 2-bay | thermal −8 |
| skid-mod-wash | 1-bay | thermal −6 |
| skid-iso-20-plant | composed | compute 0–1, battery 2–3, power-heat 4, wash 5. Pyrolysis + water sit in a second chassis |

### 3.3 Synthetic diesel (10)

Path: oil crops on poor soil (Jatropha, Pongamia, Camelina) **or** sunflowers on mining/lead soil → press → blend with pyrolysis oil → hydrogen from ceramic furnace heated by sand battery → hydrotreat → **synthetic diesel**.

Taxa are kit `made:taxonLabel`, made_world fiction, **not** biosphere encyclopedia records.

| Slug | Class / role |
|---|---|
| jatropha-stand, pongamia-tree, camelina-plot | `made:OilCropStand`, soilRole `poor_soil_oil_crop`, product `crop_oil` |
| sunflower-phytoremediation | `made:PhytoremediationBed`, soilRole `phytoremediation` |
| skid-mod-oil-press | 2-bay, product `crop_oil` |
| skid-mod-oil-blend | 1-bay, product `blend_oil` |
| skid-mod-hydrotreat | 2-bay, product `synthetic_diesel` |
| skid-mod-ceramic-h2 | 2-bay, product `hydrogen`, thermal −28 |
| skid-mod-sand-battery | 2-bay, product `heat`, thermal +18 |
| skid-iso-20-synfuel | composed: sand 0–1, ceramic-h2 2–3, hydrotreat 4–5; blend oil in from a neighbour (press + pyrolysis) |

### 3.4 Ecosystem loop (8)

Same crops’ residue / press cake / pyrolysis plastic → filament, bricks, biochar. Organics → vermicast. Sewage → urea fertiliser. Greywater → reed bed → natural pool / irrigation.

| Slug | Pathway | Product |
|---|---|---|
| worm-farm | fertility | vermicast |
| natural-pool | water_cycle | living_water |
| reed-bed-wetland | water_cycle | treated_water |
| skid-mod-filament | crop_materials | filament (thermal −4) |
| skid-mod-brick-press | crop_materials | brick (thermal −3) |
| skid-mod-urea-recovery | fertility | urea_fertiliser (thermal −6; seats with wash/water) |
| skid-mod-biochar | crop_materials | biochar (thermal +14) |
| skid-iso-20-materials | crop_materials | filament, brick, biochar — biochar 0–1, brick 2–3, filament 4–5 |

Pathways in the ontology: `syn_diesel` | `crop_materials` | `fertility` | `water_cycle`.

---

## 4. Latest wave — STEM ontology for QualiaDB evaluation

**Intent:** every kit type carries ontological structure that QualiaDB (N3Logic + SHACL) can use so **additions made by others later** are evaluated against the same STEM factors.

This is the 3-stage analog used elsewhere (ShEx → N3Logic → SHACL). For this kit: **class/property vocab + N3Logic rules + SHACL NodeShapes**, sealed to `.q42`, ingested.

### 4.1 How a future addition is checked

1. Author N3 as `made:Artefact` plus the matching class (`made:SkidBayModule`, `made:SynDieselTrain`, `made:OilCropStand`, …).
2. Declare STEM predicates (placement, bay, thermal, pathway, QUDT price, mass/energy).
3. `synth_compile_q42` + `ingest_to_graph`.
4. QualiaDB evaluates against kit shapes (closed-world) and fires N3Logic (attaches `made:stemFactor` or `made:stemViolation`).

Instance shapes also live **inside each slug** `artefact.n3` / `shapes.shacl.ttl`, so a standalone `dist/artefact.q42` is evaluable even without the kit vault. Kit-level `sh:targetClass made:Artefact` is the shared rule-set for third parties.

Kit catalog individuals (`kit:ablution`, etc.) are **type records**. Full geometry/placement/price SHACL targets **`made:Artefact`** (`design:rev1`), not the catalog stubs.

### 4.2 SHACL NodeShapes (`shapes.shacl.ttl`)

| Shape | Targets | Checks |
|---|---|---|
| `kit:CivicsFacilityShape` | `made:Artefact` | length/width/height > 0, curbMassKg > 0, substrate enum, waterRelation, collision, mount, hasComponent, hasCostEstimate → CostEstimateShape, annualEnergyKWh |
| `kit:CostEstimateShape` | `made:CostEstimate` | `qudt:numericValue`, `qudt:unit unit:AUD`, priceYear, priceStatus `working-assumption` \| `site-quote`, priceBasis |
| `kit:IsoSkidFormFactorShape` | `made:IsoSkidFormFactor` | bayCount **6**, bayPitchM 0.85–0.95, isoLength `20ft` |
| `kit:SkidBayModuleShape` | `made:SkidBayModule` | baySpan 1–2, fitsFormFactor `iso_skid_20` |
| `kit:ComposedPlantShape` | `made:ComposedPlant` | skidRole `composed_plant`, bayCount 6 |
| `kit:PathwayDeclaredShape` | subjects of `made:pathway` | pathway in the four names; product minCount 1 |
| `kit:SynDieselTrainShape` | `made:SynDieselTrain` | pathway `syn_diesel`; product in crop_oil / blend_oil / hydrogen / heat / synthetic_diesel; baySpan 1–2 |
| `kit:OilCropStandShape` | `made:OilCropStand` | taxonLabel, soilRole, pathway, product `crop_oil` |
| `kit:PhytoremediationBedShape` | `made:PhytoremediationBed` | taxonLabel, soilRole `phytoremediation` |
| `kit:CropMaterialsTrainShape` | `made:CropMaterialsTrain` | pathway, product filament \| brick \| biochar, feedstock |
| `kit:FertilityTrainShape` | `made:FertilityTrain` | pathway fertility, product urea_fertiliser \| vermicast, feedstock |
| `kit:WormFarmShape` / `ReedBedWetlandShape` / `NaturalPoolShape` | those classes | pathway + product (+ feedstock on worm/reed) |
| `kit:ThermalCoupledShape` | subjects of `made:thermalExportKw` | decimal |
| `kit:PlaceBindingShape` | `civics:Place` | geo:hasGeometry, civics:asgsEdition, civics:stewardConsent |

Per-slug instance shape: `design:ArtefactShape` `sh:targetNode design:rev1` with `sh:node kit:CivicsFacilityShape` plus extras from LOGIC (baySpan, pathway, thermal, taxon, feedstock).

### 4.3 N3Logic STEM factors (`rules.n3` + kit individuals)

`made:StemFactor` individuals; `kit:rev1 civics:evaluatesAdditionsAgainst` all of them.

| Factor | Meaning |
|---|---|
| `kit:factorPlacementDeclared` | substrate, waterRelation, collision, breakImpulseN, mount |
| `kit:factorBayFit` | 6×0.90 m rack; module span 1–2; BayBus / end-wall couple |
| `kit:factorThermalBus` | + export waste heat, − import heat |
| `kit:factorPriceQudt` | QUDT AUD; working-assumption is not a Place upgrade claim |
| `kit:factorMassEnergyDeclared` | curbMassKg; annualEnergyKWh (negative = generation) |
| `kit:factorFeedstockProductDeclared` | pathway assets name feedstock and product |
| `kit:factorSynDieselCompleteness` | composed syn_diesel plant **requires hydrogen and blend oil** |
| `kit:factorCropMaterialsOfftake` | residue → filament, brick, biochar |
| `kit:factorFertilityLoop` | organics → vermicast; sewage → urea |
| `kit:factorWaterCycle` | greywater → reed bed → pool / irrigation |
| `kit:factorAfloatOnWater` | `water_surface` travels with `waterRelation afloat`; mismatch → `made:stemViolation` |
| `kit:factorPlaceBinding` | named Place upgrade needs geometry + ASGS + consent |

Example violations already encoded:

- `afloat_required_on_water_surface`
- `water_surface_required_when_afloat`
- `bay_span_exceeds_two`

Placement closures (sit_slab_on_grade, float_on_waterline, seat_in_iso_skid_bay, …) and collision closures (stop_actor, fracture_if_impulse_exceeds_breakImpulseN, …) are in both kit `rules.n3` and every `artefact.n3`.

### 4.4 Pricing (already on every artefact)

- `qudt:numericValue` + `unit:AUD`
- `made:priceYear` 2026
- `made:priceStatus` `working-assumption` until a **D08 site quote**
- `made:priceBasis` `real-AUD-ex-GST` (opex: per-year)
- Not a quote. Not a Place upgrade claim.

### 4.5 Placement / collision (already on every artefact)

`substrate`: `engineered_pad` | `compacted_grade` | `soil_footings` | `soil_rooted` | `soil_bed` | `water_surface`

`waterRelation`: `above_grade` | `afloat`

`collision`: `static_stop` | `breakable` | `rooted_sway` | `yield_then_stop`

XPBD `ground_y` 0 except pontoon `waterline_y` 0.22. Host must admit these at play. **Float/break/bump have not been verified on world_server 8800.**

---

## 5. Public datasets (graph-first, later Place binding)

Bookmarks exist; observations stay observations. Do not treat area stats as a named person’s story.

| ID | Dataset | Must not |
|---|---|---|
| D03 | ABS Data by region | treat an area figure as a named person |
| D04 | ABS SEIFA 2021 | rank an individual, or treat ranks as money |
| D05 | AIHW SHS | equate SHS clients with campground demand |
| D02 | BOM solar | treat annual average as peak/outage performance |
| D10 | AEMO IASR / ISP | use system-scale numbers as community islanded capacity without adaptation |
| D28 | AEMO DER Register | treat aggregated DER as a community’s islanded capacity |
| D08 | site quote | required before a Place upgrade claim |

Ingest path: bookmark → fetch `.synth/inbox` → PROV/DCAT wrap → N3 → `.q42` → `query_sparql`. Live OSM/DEM/STAC is opt-in later.

---

## 6. Quality honesty

Stills are **kit CAD / low-poly**, not production art. Parts must overlap for boolean union (disjoint boxes float). Revolve radii must stay positive (E701).

Known visual notes (meshes already accepted; do not re-emit unless CAD is broken):

- Verifier `bbox_diagonal` ~1.86 m on ISO containers vs visual ~6 m — stills are authoritative.
- Same bbox quirk on synfuel plant, materials plant, natural-pool.
- Poultry: open rails so hens read. Fruit: limbs + hanging spheres. Livestock three-quarter still looks at the back wall (side view is the readable one).
- Garden/citrus still schematic.

**Do not re-emit the 50 CAD slugs** unless a shape/CAD bug requires it. Ontology regen is `_grounds_ontology_emit.py` only.

---

## 7. How to add a new type (Gemini or a third party)

1. Add a LOGIC entry in `_civics_asset_logic.py` (mass, substrate, water, collision, mount, ports, price, energy; plus bay/pathway/thermal/taxon as applicable).
2. CAD emitter using existing helpers (`box`, `cyl_y`, `loft`, `revolve`, `sweep_assembly_profile`, overlap for union). Cream / timber / teal / solar / grey language already in the emitters.
3. Type it in `kit.n3` with the correct class.
4. Run the emitter (writes vibe + artefact.n3 + shapes.shacl.ttl) **or** ontology-only regen if CAD already exists.
5. `synth_compile_q42` on `artefact.n3` and, if kit.n3/shapes/rules changed, regenerate `kit-bundle.n3` and reseal kit (`…-20261203-j.q42` next), `ingest_to_graph`, copy dist.
6. Produce production16 only if CAD changed; inspect three-quarter stills.
7. Confirm the new individual satisfies the matching SHACL shape and receives the matching `made:stemFactor`s.

A bay module that omits `baySpan`, or a syn-diesel composed plant that never declares hydrogen / blend oil, **should fail**.

---

## 8. What is done vs open

**Done**

- 50 kit types, production16 meshes in `poiesis/<slug>/dist`
- Placement, collision, pricing, actuation N3/XPBD on all 50
- ISO skid rack architecture
- Syn-diesel path (CAD only)
- Ecosystem loop (CAD only)
- Kit-level + per-slug SHACL and N3Logic STEM factors
- Kit seal **i** ingested; 50 `dist/artefact.q42` resealed `*-20261203-i`

**Open / for Gemini to incorporate or instruct**

- Host admission of placement/collision at play on 8800 (float, break, bump not verified)
- Bind a **real Place** (WGS84/ASGS/consent) and stream viewport-specific `.10d`
- Ingest public dataset `.q42` observations and query them from productions (do not invent socioeconomic numbers in mesh vibes)
- Whether SHACL SPARQL constraints (graph-wide pathway completeness across several modules) should be added; current completeness is N3Logic flags + class shapes, because `validate_shacl` on this daemon is a low-level quin API
- Whether a ShEx layer is wanted (anatomy pipeline has ShEx; this kit shipped N3Logic + SHACL)
- Further kit types (more flora/fauna, more dignity plant, more offtakes) — they must declare STEM predicates and compile against these shapes
- Visitor-visible noticeboard / jobs / pricing behaviours in the world host
- Do not treat this as a municipal jobs programme or a wage-substitution design

**Do not**

- Re-seal or re-produce CAD “to be tidy”
- Write process recipes
- Write QualiaDB/Webizen/peace-infrastructure trees
- Kill 8800 or Synth MCP
- Rebuild wasm
- Commit unless asked
- Expand wage/civic sermons into the ontology

---

## 9. Compile reminder

```
source_path: poiesis/community-grounds-kit/ontology/kit-bundle.n3
out_q42:    community-grounds-kit-20261203-<letter>.q42   # create-only
format:     n3
ingest_to_graph: true
```

Then copy to `poiesis/community-grounds-kit/dist/community-grounds-kit.q42` and a dated copy.

Per slug: `poiesis/<slug>/ontology/artefact.n3` → `<slug>-20261203-<letter>.q42` → `poiesis/<slug>/dist/artefact.q42`.
