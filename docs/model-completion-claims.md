<!-- Copyright (c) 2026 Timothy Charles Holborn. Licensed under CC BY-NC-ND 4.0 -->
# Model Completion Claims — `community-grounds-kit`

- **Timestamp (UTC):** `2026-12-29T00:54:35.626474+00:00`
- **Maturity Tier:** `M1` (Track B `SOTA-11` verified binary upgrade; human art review pending)
- **Art Approval:** `"PENDING_HUMAN_REVIEW"` (never self-awarded)
- **License / Policy:** `CC-BY-NC-ND-4.0` / `PC-PAYDOWN-1.0`

## Artifact SHA-256 & Metrics
- **Primary Runtime `.10d`:** `dist/community-grounds-kit-pbr.10d` (`0e94c2fafdff4a92a3c7d6e132cd2848b599c42561e66423ddeb8029f34610e4`, `101568` B, `non_render_ratio=0.0`)
- **Sealed `.hmc` (`QBDL` v1):** `dist/community-grounds-kit.hmc` (`926aaa3614b4ac4c439c98d812218e941b6caa8899a6b4da7c7ff7e65aee2b06`, `37543936` B, `ktx2_count=6`, `res=1024x1024`)
- **Geometry:** `2626` verts, `1920` tris, `dims=[11.05, 4.5, 7.9]`, `min_y=0.0`
- **UV Coverage:** `u=[0.023, 0.944]`, `v=[0.02, 0.98]` (`96.0%` V)
- **Materials:** `2` (`MAT5` unit factor lock `base_color=[1,1,1,1]`, `roughness=1.0`, `TXVR 0x0412`)
- **Skeletal Rig:** `has_skl2=False`

## Delivery Targets (`REQ-ASSET-01`)
| Target | Path | Status | Evidence |
|---|---|---|---|
| **Open Master (Editable)** | `dist/open-master/community-grounds-kit-open-master.json` | Sealed | `master_10d` + source `.vibe` + `.qar` backup |
| **Film (`H5`)** | `dist/derivatives/community-grounds-kit-film-h5.10d` | Generated | `sha256=20b44d0f278c5f03...` |
| **Open-World Game (`H4` slim)** | `dist/derivatives/community-grounds-kit-game-h4-slim.10d` | Generated | `sha256=0e94c2fafdff4a92...` |
| **Cartoon (Stylized)** | `dist/derivatives/community-grounds-kit-cartoon.10d` | Generated | `sha256=6513d9e564346758...` |

## Honest Open IDs
- `HG-4`: Human visual art acceptance (`art_approval: "PENDING_HUMAN_REVIEW"`).
- Note: Procedural PBR texture synthesis / neural-v2 promotion completed; hero photogrammetry/sculpting polish remains open for human art-director sign-off.
