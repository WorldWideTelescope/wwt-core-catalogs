
### 2026-12-11 — 2 new images (Carina panorama, Cas A dust map)

- Refresh: 300 candidates; `find_new.py` → 6 new: `potm2611a`–`e` (December Picture of the
  Month, WR 25 region of the Carina Nebula) and `weic2624a` (Cassiopeia A, MIRI).
- `potm2611b`–`e` are close-ups cut from `potm2611a` at the same 0.031″/px → moved to
  `rejects/` (user rule: keep the larger image unless the crop is sharper).
- Fetched + tiled `potm2611a` (34,188 × 11,215 px, 8 levels, 804 MB) and `weic2624a`
  (14 MB) with `tile_large.py`; `build_deliverable.py --tag-feed jwst` →
  `_merge/jwst-new-2026-12-merged.wtml` (2 places, 0 artifacts).
- `weic2624a` has the same ESA title as `weic2311a` ("Cassiopeia A (MIRI Image)") but is a new
  rendering (dust-composition colours, 2026 release), so it's kept and renamed
  "Cassiopeia A (MIRI image, 2026)".
- Ingested on branch `jwst-update-2026-12` (`--cx-handle=jwst`, prepended to
  `catfiles/jwst.yml`; bands IR via `bandpass/apply_bands_to.py`) → emitted `jwst.wtml`
  293 places. Upload `processed/potm2611a/` and `processed/weic2624a/` → `feeds/jwst/<id>/`.
