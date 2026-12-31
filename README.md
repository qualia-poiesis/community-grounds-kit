# Community grounds civics kit

Types stream as `.10d` / N3 / `.q42`. Viewport time selects which embodiments are admitted (about 10,000 years ago, 100 years ago, 10 years ago, present, about 5 years ahead). Hypothetical upgrades bind to a real place after that place's information is ingested.

The draft website is a subset. Town-scale generation, storage and microgrid sit beside hot showers, laundry, meals, water, work noticeboards and powered bays.

Existing poiesis hall / workshop / bay-scale solar rack / growing station / mast / barn / windpump stay as they are. The historical `community_civic_hall` DID is the existing hall slug.

Public datasets (ABS, AIHW, BOM, AEMO) enter QualiaDB as sealed observations.

Authoring: `python <workspace>/poiesis\_community_grounds_emit.py`
Ontology: `ontology/kit.n3` (classes and kit individuals), `ontology/shapes.shacl.ttl` (STEM SHACL), `ontology/rules.n3` (N3Logic). Compile `ontology/kit-bundle.n3` to `.q42`.

Future additions are evaluated against STEM factors in QualiaDB: placement (substrate, water relation, collision), ISO skid bay fit (six bays at 0.90 m, module span 1–2), thermal bus (positive export / negative import), QUDT AUD price, mass and annual energy, feedstock/product on a pathway, syn-diesel completeness (crop oil + pyrolysis oil + hydrogen), crop-materials offtakes, fertility loop, water cycle, and Place binding (WGS84, ASGS, steward consent) before a named-town upgrade is claimed. CAD of plant, not process recipes.
