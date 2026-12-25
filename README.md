# DJ metadata catalog

Public source-attributed DJ metadata and static artist pages. English records live in `data/djs/en/<id>.json`, described by `data/dj.schema.json`. Simplified Chinese records live in `data/djs/zh-CN/<id>.json` and use `data/dj.zh-CN.schema.json`. Each record shares the English filename and stable ID.

## Scope

Collect the latest DJ Mag ranking edition only. Historical year links are excluded, not followed. Include ranks beyond 100 only if the current edition actually provides them; do not manufacture additional artists to meet a numerical target. The observed 2026 page supplies 100 artists. Prior-year links alone are not a reason to expand collection.

Refresh annually, not weekly. Prepared Actions schedule: November 15 at 04:17 Asia/Hong_Kong. Collection remains gated by `SOURCE_COLLECTION_ENABLED` (not enabled) until the existing access denial is resolved. Publishing the workflow alone is not activation. Manual commissioning requires the source-access gate to be enabled only after the access denial is resolved. Scheduled execution additionally requires `DJ_ANNUAL_SYNC_ENABLED=true`; leave this separate annual gate unset until a complete manual run and deployed catalogs are verified. Neither a manual run nor this code change enables annual refresh automatically. The annual workflow collects current profiles with a 1,000-profile safety budget and 350-minute maximum; any incomplete coverage must be reported, not hidden.

## Data

Rank and edition year remain separate from fetch/publication dates. Preserve verified ranking history already collected, without proactively crawling historical editions. Origin is distinct from nationality/citizenship. Explicit profile labels, style, best-known-for, movement/place delta, article metadata and image source links are retained with provenance. Publisher social accounts are never mistaken for artist accounts. Missing birth date, gender or nationality stays unknown; no inference from names/images. The description field stores the complete explicitly scoped editorial profile body when available, with paragraph breaks and internal source provenance. Missing bodies stay null; short teasers and generated summaries are not substituted. Age should be calculated from verified birth date at display time.

Simplified Chinese records include sourced localized names, typed aliases with language tags, and original descriptions. A null localized name indicates that the research did not establish a Chinese name. Source `fields` point to values in the same record. For imported research, `retrieved_at` records when the cited evidence was read from the research file. The static build excludes source research exports.

## Commands

```
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
python scripts/sync.py
python scripts/enrich_profiles.py --max-profiles 1000
python scripts/build_site.py
```

Requests honor robots and a minimum 10-second delay, fail on unexpected hosts/structure, and never bypass access controls. Profile writes checkpoint atomically; collection failure does not publish a partial workflow result.

The profile budget limits work per attempt, not the acceptance target. Enrichment succeeds only after every stored current-edition profile is fetched and validated during that run. Timeouts or budget exhaustion preserve successful checkpoints and fail the run; older-edition-only artists are retained without being collected. Missing factual fields remain unknown even after a successful fetch. Ranking refresh preserves the original attribution of retained facts and any explicitly sourced previous rank whose edition, rank and source identity are unchanged.

## Current checkpoint

100 current-year ranking records and image source links; 24 profiles enriched with source labels and exact movement. The remaining 76 are not represented as complete. The original reviewed HTTP collector resumed successfully after the earlier policy denial, then checkpointed 24 profiles before the execution service returned a further djmag.com network-policy denial. Black Coffee was subsequently collected successfully. No alternate route or automatic retry is used. Annual collection remains disabled pending complete validated operation.

The catalog is live at https://yuxiaoli.github.io/djmag-data/ . Stable discovery index: `data/index.json`; each entry links its English JSON record at `data/djs/en/<id>.json` and its unchanged detail page. Builds also publish `data/djs/<id>.json` as a compatibility alias, not as a tracked source record. Generated ranking summaries have been removed from the biography field. Profile pages render collected descriptions and hide source links/sections; JSON retains provenance. Unknown birth date/gender render empty; From and DJ style appear once. Missing profile fields remain explicitly unknown. Movement text and source place value are retained without inferring previous ranks.

## Follow-on integration

Half Saints / Vegas Party Menu daily DJ listings should link stable `/djs/<id>.html` pages and show annual rank with its year, not a fabricated daily ranking. Join through stable IDs and explicitly reviewed aliases. Preserve original event descriptions, arrival times, schedules and fallback text. Ambiguous or unnamed performers remain unmatched; genre strings and event titles are not artists.

## Attribution

DJ Mag: https://djmag.com/top100djs . Independent project, not affiliated with DJ Mag. Source text and images retain their owners' rights. The 2026 DJ portraits are served from the dedicated R2 bucket `djmag-images` at `https://djmag-images.vectorindex.cloud/2026/`. Each record retains its original `image.url` and source attribution; `image.hosted_url` is the verified delivery URL used by both catalog cards and detail pages. Image files are not committed to Git. Hosting does not change the source owners' rights or imply that an unrecorded license was granted. If a later enrichment changes the source image, refresh its hosted copy before publishing that edition. Wikidata CC0 structured facts may later enrich missing fields with provenance; image licensing is separate.

Pages workflow is manual-only and Pages uses GitHub Actions. Source publication alone does not trigger deployment or collection.
