# Asset Upgrade & Publication Audit — `community-grounds-kit`

- **Local Path:** `<workspace>/poiesis\community-grounds-kit`
- **Target GitHub Repository:** `https://github.com/qualia-poiesis/community-grounds-kit` (**NOT ON GITHUB**)
- **Asset Family:** `community_grounds_civics_kit`
- **Assigned Execution Batch:** **Wave 6b — Community Grounds Civics & Rural Infrastructure Kit**
- **Involves Human Beings (`selfhood.n3` / `agency.n3`):** `True`
- **Synth `0.0.41.22` `verify-outputs` Status:** `pass`
- **Active `webizen-website` References:** None wired yet

---

## 1. Current Container, Geometry & Binary State

| Deliverable / Check | Present / Value | Notes |
| :--- | :--- | :--- |
| **`.hmc` Container (`QBDL` v1)** | `0` file(s) | **MISSING — must seal `.hmc`** |
| **Streaming LODs (`dist/lods/*.10d`)** | `0` file(s) | Target: `lod0`, `lod1`, `lod2` (+ `rhizosphere` for flora) |
| **Compiled `.q42` Vaults** | `community-grounds-kit-20261203-a.q42, community-grounds-kit-20261203-b.q42, community-grounds-kit-20261203-c.q42, community-grounds-kit-20261203-d.q42, community-grounds-kit-20261203-e.q42, community-grounds-kit-20261203-g.q42, community-grounds-kit-20261203-h.q42, community-grounds-kit-20261203-i.q42, community-grounds-kit.q42` | Target: `index.q42` + `artefact.q42` |
| **Matter `.m64` / Field `.emf` / Audio `.qac`** | `m64=0`, `emf=0`, `qac=0` | Bidirectionally coupled physical & spectral sidecars |
| **VibeScript Recipe (`none`)** | `0` morphism calls (`0` distinct) | `actuation.vibe` present: `False` |
| **Git State** | `init=False`, `commits=0`, `dirty=0` | Remote: `UNSET` |

---

## 2. Ontological, SHACL/N3 & W3C Solid Alignment Status

- **`manifest.q42.yaml` (`yaml-ld-q42` v2):** `True` | **`L0`–`L6` Strata:** `True` (`L6_QuantumPhysics`: `True`)
- **10D Coordinates:** `False` | **3 Delivery Profiles (`film`/`open_world_game`/`cartoon`):** `False` | **Component/Organ BOM:** `False`
- **N3Logic (`.n3`) Files:** `3` | **SHACL (`shapes.shacl.ttl`) Files:** `1` | **ShEx (`.shex`) Files:** `0` | **Legacy OWL Axioms Present:** `True`
- **QUDT Physical Units:** `True` | **Human-Being Grounding (`selfhood.n3` / `agency.n3`):** `False` | **W3C Solid Exit Metadata:** `False`
- **Google Colab High-RAM Ontology Burst Candidate (`synth colab`):** `True` *(strictly native QualiaDB/Synth runtime, `disallow_third_party_rdf_engines: true`)*

### Recommended External Ontology Bindings (`<workspace>/lod-cloud\lod-q42-ontology-index.jsonld`)
- **`enipedia`** (*Enipedia - Energy Industry Data*, tier `T1_DirectQ42Ready`, direct RDF/N3/SHACL, **Colab High-RAM Burst**)
- **`artxscienceinternational-wikidata`** (*Wikidata entry for Art × Science International*, tier `T1_DirectQ42Ready`, direct RDF/N3/SHACL)
- **`dbpedia`** (*DBpedia*, tier `T1_DirectQ42Ready`, migrate OWL -> SHACL+N3, **Colab High-RAM Burst**)

---

## 2B. Semantic Spatial, Horizon & Boundary Description (`GTOP` `0x0300` + `RCC8` `.q42` + `.m64`)

- **Current `GTOP` (`0x0300` Geometry-Topology Complex) in `.10d`:** `False` | **Primary Terrain/Hydrology Substrate:** `False`
- **Role in Spatial Scripting:** Built-Environment Footprint, Enclosure, Accessibility & Utility-Port Boundary Descriptor — enables automated site placement on terrain, NavMesh stitching, utility network hookup, and civics scripting.

### Required Structured Boundary, Horizon & Socket Contracts
- **Foundation Footprint, Leveling & Subsurface Interface (`RCC8` + `.m64`):** basal contact polygon at `y = 0.0 m`, max allowable natural ground slope before pier/pad grading (`hermite_corridor_cut_fill`), and subterranean footing/earthing/pipe trench depth.
- **Interior / Verandah / Exterior Topological Enclosure (`verify_cavity_enclosure_witness`):** weatherproof interior room cells, covered threshold/verandah transition zones, and acoustic/thermal insulation boundary.
- **Accessible Circulation & Maintenance Keep-Out Envelopes (`audit_assembly_clearance` + `navigate_funnel_orca`):** wheelchair-accessible `>= 0.92 m` doorway portals, `1.5 m` turning circles, door/shutter swing arcs, and crane/forklift service clearance.
- **Typed Utility & Modular Docking Sockets (`GTOP` `0x0300` 0-cells + `ports:`):** exact 3D socket frames + normals for AC/DC microgrid bus, potable/rainwater supply, greywater/blackwater manifold, synfuel/process pipes, ISO-20 twistlock corners (stacking/butting), and mesh-telemetry backhaul.

---

## 2C. Responsive `.q42` Environmental Logic, Online Botany Datasets, Variants & Foliage Architecture

- **Responsive Interaction Vault (`SLG-VM` `N3Logic` inside `.hmc`):** `dist/artefact.q42` (currently has `N3Logic` rules: `False`)
- **Multi-Variant `TwinFamilyManifest` (`variant_matrix.rs`) Present:** `False` | **`PROC` (`SectionType=18`) Procedural Seed Section:** `False`
- **Variant & Seeded Diversity Target:** Optional operational state / configuration variants via `IOVR` (`0x0302`) instance overrides (`new`, `weathered`, `deployed`, `stowed`).

### Declarative Cross-Entity & Responsive Environment Rules (`.q42` + `actuation.vibe`)
- **Responsive Human-Environment & Microgrid/Water Coupling (`N3Logic` in `artefact.q42`):** React declaratively to natural-person proximity/occupancy (threshold lighting, accessible door assist, acoustic damping), weather/environmental fields (rainwater roof-harvest flow into tank `.q42`, solar `.emf` irradiance -> battery SOC, high-wind awning/rotor safehold), and terrain contact (vehicle tire rutting/grass depression).

---

## 3. Rigging, Animation, Runtime Scripting, Triggers/Macros & Tiny-LLM (`p64`) Readiness

- **Current `.10d` Binary Sections:** `SKL1/SKL2=False` | `EONT (SectionType 17 Affordance Table)=False` | `MRP1 Morphs=False`
- **Current `source/actuation.vibe` State:** `missing` (`0 B`, canonical `on_tick`/`on_trigger`/`on_macro` hooks=`False`)
- **Required Rigging & Articulation:** Architectural & civics mechanism SKL2 rig (`hypermedia.kinetics.compile_skl2_rig`): `foundation_root` (`y=0`), operable `entry_doors` / `accessible_stall_doors` (hinged/sliding with ergonomic clearance), `ventilation_louvers_windows`, active utility rotors/actuators (e.g., windpump rotor+vane, hoist trolley, solar tilt, tap/standpipe), and structural wind-load modal deflection (`HOLO` `0x0306`).
- **Required Animation Clips / Blendspaces (`ABSM` / `NLA`):** `idle_ambient_utility_operation`, `entry_door_accessible_open_close`, `ventilation_or_shade_adjust`, `primary_utility_cycle (water draw / solar charge / hoist / market shutter)`, `wind_load_structural_harmonic`

### Required Event Triggers (`IntentBus` / `DirectSpaceState` / Environmental)
- `trigger.person_approach_threshold (natural person within 1.8 m -> highlight accessible affordances & door interaction)`
- `trigger.resource_threshold_alert (potable tank level / battery SOC / greywater capacity -> emit cooperative stewardship notice)`
- `trigger.community_activity_schedule (civics scenario activation -> transition lighting, shutters, and acoustic ambience)`

### Required Multi-Step Composable Macros (SHACL-Gated)
- `macro.open_for_community_use: check SHACL safety/stewardship gate -> unlock & open shutters/doors -> enable utility ports & diegetic HUD`
- `macro.stewardship_clean_and_secure: cycle wash/sanitation check -> log cooperative contribution in `.q42` -> close shutters -> standby power`

### Future Tiny-LLM (`.p64`) Preparation Contract *(Interface Prep Only — Model Weights Separate)*
- **EONT & AI Tool Projection:** Invoke `qualia.twin.evaluate_ethogram_and_entity_affordance` with `export_ai_tools: true` so every `AffordanceBinaryRecord` (`action_id`, preconditions, state deltas, `animation_clip_id`) exports a deterministic tool/macro descriptor.
- **Governed Token Decoding (`infer.decode.governed_token_step`):** Pin stable 64-bit `action_id` & `macro_id` symbols in `ontology/*.n3` so a future tiny `.p64` model (`infer.decode.governed_token_step`) selects only valid, grammar-constrained action/macro IDs — never raw joint floats.
- **Compact Observation Slot Summary:** Expose `summarize_observation(instance_state_64)` in `source/actuation.vibe` emitting <= 16 named semantic slots (< 128 tokens) for tiny-LLM context windows.
- **Closed-World SHACL + Deontic Firewall:** Gate every LLM-proposed trigger/macro through `shacl_credential_gate` + `deontic_govern` (`qualia-agency.shacl.ttl`) before `QualiaPortal` executes any `SKL2` motor or port mutation.

---

## 4. Required Updates Before Initial Release (`19` Items)

1. [ ] **[Seal HMC Bundle]** Compile and seal `dist/community-grounds-kit.hmc` (`QBDL` v1 64B-aligned container) via Synth `0.0.41.22` (`quality_profile=production16`).
2. [ ] **[Compile `dist/index.q42`]** Compile `manifest.q42.yaml` via `synth_compile_q42` into `dist/index.q42` (`NQuin48` + `Q42LEX`).
3. [ ] **[Compile `dist/artefact.q42`]** Compile N3Logic + SHACL ontology into `dist/artefact.q42`.
4. [ ] **[Physical Matter `.m64`]** Emit 64-byte constitutive/substrate `.m64` (`hypermedia.geodesy.compile_m64`) with QUDT bulk density, Young's modulus, and Mohr-Coulomb parameters.
5. [ ] **[Spectral/Thermal `.emf`]** Emit `Q42EMF64` 8x8x8 Hilbert field brick sidecar (`hypermedia.electromagnetics.compile_emf`) + `previews/spectral-slice.png`.
6. [ ] **[LOD Ladder (`lod0`..`lod2`)]** Generate explicit `lod0`, `lod1`, and `lod2` `.10d` tiers (`hypermedia.manifold.simplify` `mode=optimize`) + `dist/lods/lod-manifest.json` (currently `0` LOD files).
7. [ ] **[Structured Semantic Spatial & Boundary Description (`GTOP` `0x0300` + `RCC8` `.q42`)]** Seal anchored `GTOP` geometry-topology graph (`qualia.topology.harbour_gtop_geometry_graphs`, currently `GTOP=False`) + `RCC8`/situated spatial predicates (`qualia.q42.encode_spatial_predicates_and_situated_place_time`) encoding footprints, horizon/enclosure boundaries, clearance zones, NavMesh portals, and 3D socket anchors for deterministic VibeScript/SHACL scripting.
8. [ ] **[Responsive Environmental & Cross-Entity Logic (`dist/artefact.q42` inside `.hmc`)]** Author zero-heap `N3Logic` (`SLG-VM`) interaction rules in `ontology/` -> `dist/artefact.q42` coupling `GTOP`/`RCC8` contact, `EONT` affordances, and `actuation.vibe` (e.g., walk-through grass parting, herbivore grazing morph + physiological regrowth, perching/browsing, weather/soil/microgrid feedback).
9. [ ] **[Rigging & Articulation (`SKL2`)]** Seal articulated `SKL2` rig (`SectionType=16`, currently `missing`) — Architectural & civics mechanism SKL2 rig (`hypermedia.kinetics.compile_skl2_rig`): `foundation_root` (`y=0`), operable `entry_doors` / `accessible_stall_doors` (hinged/sliding with ergonomic clearance), `ventilation_louvers_windows`, active utility rotors/actuators (e.g., windpump rotor+vane, hoist trolley, solar tilt, tap/standpipe), and structural wind-load modal deflection (`HOLO` `0x0306`).
10. [ ] **[Triggers & Affordance Table (`EONT` `SectionType=17`)]** Seal 48-byte `AffordanceBinaryRecord` table (`qualia.manifold.compile_ssm1_and_eont_affordances`) binding `action_id`, SHACL capability hashes, `IntentBus` emitted trigger topics, state deltas, and `animation_clip_id`.
11. [ ] **[Runtime Scripting & Macros (`source/actuation.vibe`)]** Upgrade `actuation.vibe` (currently `missing`, `0 B`) to implement `on_spawn`, `on_tick`, `on_trigger`, `on_macro`, and `summarize_observation` driving `SKL2` clips `['idle_ambient_utility_operation', 'entry_door_accessible_open_close', 'ventilation_or_shade_adjust']`.
12. [ ] **[Tiny-LLM (`.p64`) Readiness Contract]** Project `export_ai_tools: true` (`qualia.twin.evaluate_ethogram_and_entity_affordance`) + grammar-constrained `action_id`/`macro_id` lexicon and SHACL/deontic firewall hooks so a future tiny `.p64` model can safely trigger macros without re-authoring the asset.
13. [ ] **[10D Coordinates]** Add `coordinates_10d: [q, v, w, x, y, z, t, alpha, mu, sigma]` in `manifest.q42.yaml`.
14. [ ] **[Three Delivery Profiles (`FILM` / `GAME` / `TOON`)]** Declare distinct `film`, `open_world_game`, and `cartoon` delivery profiles in `manifest.q42.yaml` (`ID-04`).
15. [ ] **[Hierarchical Component/Organ BOM]** Populate `components:` (for `poiesis`) or `organs:`/`anatomical_parts:` (for `intenteco`) with distinct part DIDs (`REQ-MADE-001`).
16. [ ] **[Epistemic Zone & Commons Policy Fix]** Change `epistemic_zone: "fiction"` / `fiction: true` to `epistemic_zone: "reality"` (`fiction: false`) and declare `licence_policy: "PermissiveCommons"`.
17. [ ] **[OWL -> SHACL + N3Logic Migration]** Replace open-world `owl:Class`/`owl:Restriction` axioms in `ontology/` with closed-world SHACL shapes + N3Logic rules.
18. [ ] **[Human-Being Ontology Grounding (`involvesHumanBeings: true`)]** Bind operator/occupant/steward affordances and safety/ergonomic clearances to `qualiaDB/core-ontologies/selfhood.n3`, `agency.n3`, and `qualia-agency.shacl.ttl`.
19. [ ] **[Git Init & Clean v1 Release]** Initialize Git repository (`main` branch), add `.gitignore`, set `origin` to `https://github.com/qualia-poiesis/community-grounds-kit.git`, and push single clean post-upgrade commit.

## 5. Desirable / High-Grade Enhancements (`3` Items)

1. [ ] **[Typed Functional Ports (`REQ-MADE-006`)]** Declare electrical, fluid/water, thermal, mechanical, and data/telemetry `ports:` with QUDT rated capacities.
2. [ ] **[W3C Solid Exit Strategy Metadata]** Add W3C Solid Pod export mappings (`solid:TypeIndex`, `acp:AccessControl`, lossless `.q42` <-> `.ttl`/`.nq` roundtrip provenance) aligned with `lod-cloud/solid_exit_exporter.py`.
3. [ ] **[193-Row Deliverable Dossier (`dossier/claims.json`)]** Populate/refresh pinned catalogue `2026-10-24.2` deliverable ledger (`model-completion-claims.md`).