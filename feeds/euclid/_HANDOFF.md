# Euclid feed handoff

Branch `claude/euclid-collection-7ba118` (not pushed). Nothing ingested, nothing uploaded.

## Source of record
ESA's own pages (esa.int) carry no AVM. The Euclid NASA Science Center at IPAC (ENSCI) republishes
ESA's Euclid press images on AstroPix (provider `ensci`) with AVM and links to full-resolution
originals on euclid.caltech.edu. The feed is `source_type: astropix` on the saved query
`https://www.astropix.org/link/38d0?format=json` (43 items as of 2026-11-29). Corepipe ids are
`ensci_<image_id>`; blobs go to `https://data1.wwtassets.org/feeds/euclid/ensci_<image_id>/`.

## Triage (43 AstroPix items)
- In the DB already (6): euclid20231107a–e (`packages/2023/11_euclid`), euclid20240523c (Messier 78,
  `packages/2024/05_euclid`). Their imagesets lack Xcorepipe_ids, so every `refresh` brings them back as
  candidates; they are parked in `_in_db/`. M78 was retiled here only as a placement control: its
  `processed/` output is NOT in the deliverable (don't upload it).
- Batch 1 (2026-11-14), WCS published, 16 tiled:
  - May 2024 ERO: 20240523a (Abell 2764), b (Dorado group), d (Abell 2390), e (NGC 6744).
  - Oct 2024 southern-sky mosaic: 20241015a (full 132 deg² mosaic at 10"/px) and its five zoom crops b–f.
  - Mar 2025 Q1: 20250319f (EDFS), g (EDFN), k (EDFF), l (Cat's Eye, 0.1"/px zoom of EDFN).
  - 20251002a (NGC 6505 Einstein ring, released 2025-02-10), 20251105a (dark cloud LDN 1641).
- Batch 2 (2026-11-29), NO WCS published, solved here and tiled (10): Q1 20250319d (EDFS 70x zoom),
  20250319e (EDFS 16x zoom); Q2 20260624a (galactic bulge survey); DR1-Foundation 20261112c (northern-sky
  mosaic), d (M81 group core), e (M81 disc), f (Horologium Supercluster), g (NGC 1291 wide),
  h (NGC 1291 close-up), i (Abell 3128). See "Batch 2" below.
- Duplicates (`_dupes/`): 20250319h (= l, as JPEG), i (EDFN at half size), j (= g, as JPEG), m (= k, as JPEG).
- Not sky images (`rejects/`): spacecraft artwork (20230612a, 20230901a); Q1 sky map, lens and
  morphology collages (20250319a–c); bulge location map (20260624b); DR1 all-sky survey map
  (20261112a). 20261112b is not on AstroPix.

## Batch 1: WCS fixes (candidate JSON patched; originals in `_orig_candidates/`)
- 20250319f EDFS: AstroPix WCS was wrong (RA 50.03, Dec +52.19, rot 0). The Q1 mosaics are
  galactic-aligned (EDFN/EDFF AVM rotation = -(PA of galactic north) to 0.02°), so rotation = -101.85°;
  centre registered to DSS2 Red: RA 61.231592, Dec -48.42903.
- 20250319l Cat's Eye: ReferenceDimension published as 15136², image is 15136x15224 (stretched Dec 0.6%).

The patched JSONs live only in the git-ignored `candidates/`; a later `refresh` rewrites them from
AstroPix, so re-apply the patches (and the batch-2 solutions, recorded in `astrometry.json`
`wcs_solved`) before ever re-tiling.

## Batch 1: astrometric corrections (`astrometry.json` `corrections`, applied by `build_euclid.py`)
ENSCI's AVM sits 2–4" north-west of DSS2 Red, and the database's own placements of the six existing
images differ from their AVM the same way. Each image was shifted by its own DSS2-measured offset
(or registered to an overlapping corrected Euclid image when its field is too small for DSS2).
The Q1 mosaics also had pixel-scale errors (EDFN +0.0975%: 11" at the corners; EDFF -0.044%, EDFS
-0.032%) and tiny rotations, fitted on a 3x3 grid of crops; after correction they match DSS2 to
0.8" / 0.2" / 1.2" rms. LDN 1641 is low confidence (dark cloud, few stars). The 32° Oct 2024 mosaic
(10"/px) is left as published.
**Superseded 2026-11-29 by a Gaia DR3 re-check of all 16** (the entries in `astrometry.json` now hold
the Gaia-derived values; the DSS2-era numbers above are history). The DSS2 checker (check_hips.py /
old solve.py `measure`) phase-correlated two images masked to the same footprint, which biased it
toward zero shift; corrections were therefore incomplete. Found and fixed:
- 11 solved directly with Gaia (0.10–0.93" rms, 60–424 stars): the four May 2024 EROs, Oct 2024 b/c/d,
  EDFS/EDFN/EDFF and Cat's Eye. They had been 0.2–1.9" off at the centre and up to 7.3" (EDFN) at the
  corners.
- 20241015a (32° mosaic): global TAN fit to 539 Gaia stars, 1.4 px rms (2.5 px at the ends). It was
  24" off at the centre and 344" (34 px) at the corners: ENSCI's scale was 0.25% too large.
- Too few Gaia stars, registered instead to Gaia-corrected neighbours with the fixed matcher
  (template matching against an unmasked, larger reference; sign checked with a planted 5" shift):
  20241015e -> d, 20241015f -> e (shift only), 20251002a NGC 6505 -> EDFN (shift only),
  20250319d (batch 2) -> the Gaia-solved 20250319e.
- 20251105a LDN 1641 unchanged (dark cloud: Gaia 39 stars at 5" rms, DSS2 crops diverge). Low confidence.
- Batch-2 solutions that used only correlation were re-tested with the fixed matcher: Abell 3128
  unchanged (and recovers a planted 2" offset exactly), M81 disc unchanged (global shift 0.1").

## Batch 2 (2026-11-29): images with no published WCS
Solutions are in `astrometry.json` `wcs_solved` (and in the git-ignored candidate JSONs used for tiling).
The "R0–R4"/"EQU"/"GAL" in ESA's file names are NOT a fixed scale or orientation: Abell 3128 ("R4-EQU")
is at 0.1"/px rotated 270°, NGC 1291 close-up ("R4-EQU") is north-up; the bulge is 0.40"/px although
ESA's 4.8 deg² suggests 0.32 (that's the data area, not the frame).

| id | what | how | check |
|---|---|---|---|
| 20250319d | EDFS 70x zoom | vs corrected EDFS + Gaia frame offset from 20250319e | corr 0.68 |
| 20250319e | EDFS 16x zoom | vs EDFS, then Gaia | 102 stars 0.12" |
| 20260624a | galactic bulge | FFT search vs DSS2, then Gaia | 161 stars 0.49" |
| 20261112c | northern mosaic (41x23°) | galactic TAN, global Gaia fit | 1453 stars 0.65 px |
| 20261112d | M81 group core | FFT search vs Legacy DR10, then Gaia | 192 stars 0.24" |
| 20261112e | M81 disc | FFT search + crop fit vs Legacy DR10 | corr 0.73 (few stars) |
| 20261112f | Horologium | anchors NGC 1316/1291, then Gaia | 330 stars 1.1 px |
| 20261112g | NGC 1291 wide | Gaia, then RESAMPLED to TAN (see below) | 337 stars 1.2" |
| 20261112h | NGC 1291 close-up | FFT search vs Legacy DR10, then Gaia | 63 stars 0.16" |
| 20261112i | Abell 3128 | FFT search + crop fit vs Legacy DR10 | corr 0.82 (few stars) |

- 20261112g: ESA's image has non-square pixels (x 1.1951"/px vs y 1.1897", 0.45%) and quadratic
  distortion: 16" rms against Gaia as a similarity, which WWT can't represent. It was warped onto a
  square-pixel TAN grid with a cubic fit to 354 Gaia stars (`_resampled/`, original in
  `_resampled/orig/`); the tiles are from the resampled image (15830x8863).
- 20261112c: one TAN projection with galactic north up (tangent RA 178.04283, Dec 71.60432 at the
  image centre, 10.0001"/px, rotation 161.306°) fits both blocks of the mosaic; local similarity fits
  around M81 fail by 100–500" because of TAN's off-axis stretch over 41°.
- 20260624a bands: Euclid VIS luminance coloured with CFHT MegaCam u/g/r (no NISP), so BandPass
  "Visible" (build_euclid.py `SINGLE_CAMERA`), not Multi.
- References used: Gaia DR3 via GAVO TAP (`gaia.dr3lite`) or IRSA TAP; CDS hips2fits (Legacy Surveys
  DR10 colour, DSS2 colour). ESA's Gaia TAP returned an HTML page; VizieR was down; SkyView throttles.
- Scripts (side-session notes folder `euclid-scripts/`): `starsolve.py` (Gaia star matching),
  `search.py` (FFT scale/rotation/position search vs a HiPS, `--hp` high-pass), `solve.py`
  (correlation refinement), `projfit.py` (projection/distortion diagnosis), `resample_tan.py`,
  `stage_solution.py` (writes a solution into a candidate JSON and checks corepipe's round trip),
  `recheck.py` / `apply_gaia.py` (Gaia re-check of a delivered WTML and the matching correction).
  Don't trust `check_hips.py`'s shifts (zero-biased, see above); `solve.py`'s `measure` is fixed.

## Build
`cd feeds/euclid && python build_euclid.py --out euclid.wtml <ids>` writes
`processed/<id>/index.wtml` (BandPass = dominant band, Xbands/Xdominant_band kept, like `cattool emit`)
and `euclid.wtml` (BandPass="Multi" for composites; the ingest input: new Places only, newest first).

## Ingest (NOT done) — the existing six must not go through ingest
`cattool ingest` reuses an imageset by URL but always mints a new Place, so `euclid.wtml` holds only the
new images and `catfiles/euclid.yml` already lists the six existing Place UUIDs. From the repo root:

    $WWTPY cattool.py ingest feeds/euclid/euclid.wtml --cx-handle=skip --prepend-to=catfiles/euclid.yml
    $WWTPY cattool.py emit

Dry run on 2026-11-14 (batch 1) in a throwaway copy: additions only (imagesets in
`imagesets/sky__multi.xml` with BandPass="Multi", Xbands, Xdominant_band, Xcxstatus="skip",
Xcorepipe_ids, Xastropix_ids; Places in `places/sky_ra*.yml`); `catfiles/euclid.yml` gets the new
Places above the existing six; emitted WTML written BandPass="IR"; no `&amp;amp;`.

## Upload (user)
`feeds/euclid/processed/ensci_<id>/` -> `data1.wwtassets.org/feeds/euclid/ensci_<id>/` for every id in
`euclid.wtml` (NOT ensci_euclid20240523c), plus `feeds/euclid/processed/thumb.jpg` ->
`data1.wwtassets.org/feeds/euclid/thumb.jpg` (folder + Explore-root thumbnail). Then
`check_blobs.py feeds/euclid/euclid.wtml`.
Publish (user, after ingest + emit): `euclid.wtml`, `exploreroot6.wtml`, `explorerootweb.wtml` ->
wwtfiles `catalog`; bump DataVersion.
The working files (cache_done originals, processed tiles, `_resampled/`) are git-ignored and live in
this worktree: move `feeds/euclid/` contents to the main checkout before removing the worktree.

## HiPS (asked: can WWT use a Euclid all-sky HiPS as a background?)
No all-sky Euclid HiPS exists. CDS (not ESA) publishes Euclid HiPS: `CDS/P/Euclid/ERO/color` (+ VIS,
NISP Y/J/H; ~0.027% of the sky), `CDS/P/Euclid/ERO/FirstImages`, `CDS/P/Euclid/Q1/color` (+ per band;
0.163% ≈ 67 deg², CC BY-NC 3.0 IGO), `CDS/P/Euclid/Q1/color-azulero` (2026-08-31),
`CDS/P/Euclid/NGC6505-Einstein-Ring`. ESA's Q1/Q2 pages say ESASky carries Euclid HiPS too. No DR1 HiPS
in the IVOA HiPS registry as of 2026-11-29 (DR1-Foundation, 12 Nov 2026, covers ~1,900 deg² ≈ 4.6%;
full DR1 mid-2027). WWT can draw these as Projection="Healpix" imagesets
(`.../Norder{0}/Dir{1}/Npix{2}`), but WWT's live `catalog.aspx?W=hips` snapshot (1,071 CDS HiPS) has
no Euclid entry. They'd need adding by hand, as foreground/overlay surveys, not backgrounds.

## Decided (user)
- 2026-11-14: keep the Oct 2024 zoom crops (20241015b–f) and the Cat's Eye. Rubin's "full field of view
  only" rule doesn't apply to Euclid: its full fields are downsampled previews, so the crops carry detail
  nothing else has. (Same for the EDFS 70x/16x zooms and the NGC 1291 / M81 close-ups in batch 2.)
- 2026-11-14: folder thumbnail is a picture of the spacecraft. ESA's photos of the real hardware
  (M. Pédoussaut, S. Corvaja) are "ESA Standard Licence" only, so it is a 96x45 crop (box
  828,530-3473,1770) of ESA's render "Euclid spacecraft" (2023-06; credit "ESA. Acknowledgement: Work
  performed by ATG under contract for ESA."; CC BY-SA 3.0 IGO). Source in `_thumbsrc/`, output
  `processed/thumb.jpg`.
- 2026-11-14: Explore root: "Euclid" added after Rubin in exploreroot6.yml (http thumbnail) and
  explorerootweb.yml (https).
- 2026-11-29: align and tile all 10 remaining sky images (batch 2).

## Environment gotcha
In this Git Bash on Windows, `cat >> file` overwrote the START of an existing file instead of
appending (this file lost its first 1.2 kB in commit 3fb991c). Rewrite files whole instead.
