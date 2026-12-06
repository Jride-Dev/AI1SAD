# Project Status

## Current Snapshot

- Current phase number: Phase 26C Australian Archival Newspaper Source Tracker - implemented
- Target full working-version launch: September 7, 2026.
- AI1SAD is targeting a full working-version launch on September 7, 2026. Current development is focused on evidence provenance, staged upstream data review, replay explainability, UAV operator workflows, and public-safe surveillance outputs.
- Latest completed committed phase: Phase 26B follow-up first real-world AI1SAD Shark-Human Incident Registry case
- Latest local implementation: source-linked Handkerchief Beach fatality in the registry and public-safe globe overlay; not yet deployed
- Handkerchief Beach validation: 28 focused tests and 358 full backend tests passed (two existing FastAPI deprecation warnings). The existing overlay handles the record without a MongoDB write or frontend change.
- Latest bounded source addition: Hal's Sharks Happen workbook imported as `864` private, attributed source records with duplicate comparison and separate Mongo persistence; no automatic merge or registry promotion
- Latest local product view: the 1990-2026 Incident Globe presents `4,090` deduplicated, source-attributed records with decade, outcome, and Provoked/Unprovoked filters. `2,704` records have validated map points and all `1,386` unresolved records remain visible through a searchable country/region-filtered ledger with full incident infographics. The unresolved location-resolution summary contains `1,240` named-locality, `92` region-only, `53` country-only, and `1` no-location record. The mapped total includes `531` source coordinates, `1,776` contextual CSV2GEO results, `396` reviewed GeoNames results, and one reviewed public-registry named-beach centroid. The 1990-1999 layer contains `691` records, with `452` mapped and `239` unresolved. The projection excludes `205` explicit invalid/no-shark-involvement rows, attaches `110` reviewed exact Sharks Happen matches, and retains `406` standalone Sharks Happen records.
- Deployment status: the Cloudflare Workers Static Assets frontend, Incident Globe, apex/`www` DNS, TLS, Email Routing, Render API, MongoDB Atlas connection, and `api.ai1sad.org` custom domain are live. The production MongoDB projection and API expose `4,090` records, `2,704` mapped, and `1,386` unresolved. GeoNames provenance will appear in the expanded API summary after the backend code deployment. Cloudflare Pages docs at `docs.ai1sad.org` remain pending. Target full working-version launch remains September 7, 2026.
- Incident Globe expansion commit: `077214b` Add 1990s incident globe layer
- Cloudflare Worker version: `7b55406e-7df9-48c4-bf0d-c16fda4ed81e`; the Unmapped Incidents explorer is live in production, while the dashboard's stale failed-build badge remains until the disconnected GitHub build trigger is reviewed and reconnected

The Unmapped Incidents explorer changes presentation only. It does not create coordinates, country centroids, source claims, warnings, alerts, replay outputs, species findings, drone observations, outcome labels, or provocation labels, and it does not expose victim names or private analyst notes. Its next handoff is source enrichment for unresolved blank/ambiguous places, case-media rights review, and pre-1990 decade expansion. Target full working-version launch remains September 7, 2026.

The October 20, 2026 Orient Beach case is recorded as a fatal recovered-body incident involving a 65-year-old open-water swimmer. Reuters, Associated Press, and TimesLIVE support the incident facts; the map uses a reviewed Orient Beach centroid. Species is unconfirmed, provocation and behavior remain unknown, victim identity is absent from the public globe projection, and the case creates no warning, alert, public-feed observation, scoring change, replay fact, or drone observation.

Coordinate-cleanup validation on October 30, 2026: focused GeoNames and Incident Globe tests pass. The MongoDB projection contains `4,090` records, `2,704` mapped, and `1,386` unresolved; the live API reports the same totals. The resolver accepted `334` previously unresolved location/region/country contexts after country, region, feature, ambiguity, and coastline checks, producing `396` mapped incident records. Blank location text (`147` incidents), unknown country mappings (`8` incidents), ambiguous names, non-place features, and weak matches remain off-map. No credentials, source claims, warning scoring, alerts, replay outputs, species findings, outcome labels, provocation labels, or frontend dependencies changed.

## Validation Counts (Backend Hosting Migration)

- Docker image build: passed with the reviewed `app/`, `providers/`, and documentation-asset runtime subset
- Container smoke test: `/health` returned `status=ok`; container health check passed; production frontend CORS origin allowed
- Full backend tests: `336 passed, 2 warnings`
- MkDocs strict build: passed with the standard Material for MkDocs advisory banner
- README local links/images check: `64` checked, `0` missing
- Secret scan on changed files: no credential values matched
- Prohibited-language scan on changed files: no matches
- Git whitespace check: passed with CRLF normalization warnings only
- No warning scoring, alerts, replay outputs, source records, fixture dates, provider behavior, frontend dependencies, or database contents changed
- Hugging Face Docker Space creation was rejected because the account lacked a paid subscription; no Space was created and no application data or MongoDB credential was transmitted
- Production Render service, MongoDB secret, custom domain, managed TLS, and production API smoke checks passed on October 3, 2026
- Production globe query returned `668` records for `decade=2020`; the API allowed `https://ai1sad.org` through CORS
- The public frontend bundle initially retained the local API fallback; the bounded frontend routing fix keeps explicit build variables authoritative while using `https://api.ai1sad.org` on production hostnames
- Cloudflare Worker version `af066447-76bf-45b4-8864-eb07ea0e35b4` deployed successfully; live visual verification confirmed `668` records, `211` mapped, and `457` unresolved for 2020-2026
- Incident Globe coordinate hardening: all unreviewed location-only cache matches are retained as unresolved, reviewed cache rows must also pass country-envelope validation, and front-face marker rendering prevents far-hemisphere bleed-through. No source coordinates, source claims, outcomes, provocation labels, scoring, alerts, replay outputs, or species findings changed.
- Incident Globe hardening deployment: MongoDB projection rebuilt with `104` rejected country mismatches; Cloudflare Worker version `f378f220-3b33-44df-a42f-6d8f67cab7ab` is live; `337` backend tests, `31` frontend tests, the frontend production build, MkDocs strict build, README links, safety scans, and whitespace validation passed.
- Incident Globe cache-trust correction: the production MongoDB projection now contains `3,398` records with `452` source-coordinate points, `2,946` unresolved records, and all `1,463` location-only cache matches withheld for review. The bounded regression suite passes `6` focused and `338` full backend tests; no source coordinates, incident claims, outcomes, provocation labels, scoring, alerts, replay outputs, or species findings changed.
- Contextual geocoding repair prepared locally: one sanitized 1900-2026 CSV2GEO batch deduplicates 26,343 coordinate-missing source rows into 4,242 context queries. Validation accepts 1,914 unique locations and rejects 2,328 for missing coordinates, low relevance, country mismatch, unknown country boundary, or more than 25 km coastline distance. The current 2000-2026 projection maps 1,927 records, including the corrected Chatham Island, Massachusetts point; `10` focused tests, `342` backend tests, `31` frontend tests, and the frontend production build pass. Pre-2000 decade publication remains future work. Target full working-version launch remains September 7, 2026.
- 1990-1999 globe expansion deployed: the MongoDB projection contains `4,089` records from 1990 through 2026, including `691` in the non-overlapping 1990-1999 layer. It maps `2,307` records overall and retains `1,782` unresolved records off-map; the 1990s layer maps `380` and retains `311` unresolved. `7` focused tests, `342` backend tests, `32` frontend tests, the production frontend build, local and production API checks, live browser verification, MkDocs strict build, all `64` README local links/images, safety scans, and whitespace validation pass. No source claims, source coordinates, outcome or provocation labels, scoring, alerts, replay outputs, species findings, or frontend dependencies changed. Target full working-version launch remains September 7, 2026.

## Major Completed Systems

- Replay framework and replay library endpoints
- Explainability engine and confidence decomposition
- Regional packs and pack-aware response annotation
- Static/offline providers:
  - Open-Meteo/NOAA wiring support
  - Biological events
  - Vessel and fishing context
  - Human exposure
  - Kelp forest habitat context
  - Hawaii benthic habitat baseline context
  - Hawaii tide/current baseline context
  - Hawaii water clarity/turbidity baseline context
- Frontend trust hardening (fail-closed live mode, explicit mock mode)
- Brand identity integration and docs portal branding
- One-click local launcher scripts
- Phase 25A vendor-neutral drone observation intake MVP in local review: mission records, telemetry ingestion, observation ingestion, map-ready feed, replay fixture support
- Phase 25B read-only MAVLink telemetry bridge committed: JSONL fixture replay, telemetry normalization, bounded batch submission, no aircraft control
- Phase 25C Drone Operator Console implemented locally: `/drone-console`, mission selector, human-entered observation form, recent feed panel, no-sighting patrol copy, and provisional species copy
- Phase 25D-A metadata-only analyst review fields implemented locally: PATCH endpoint for review updates, `analyst_review_status`, `review_outcome`, `public_review_summary`, `analyst_notes_private`, `evidence_confidence`, `media_reference_type`, `media_timestamp` enums, frontend Analyst Review Panel in drone console
- Phase 25D-B media attachment storage design and privacy review: attachment model proposal, storage backend tradeoffs, privacy visibility levels, public-feed rules, security checklist, and implementation gates documented. No storage code added.
- Post-Phase 25D hardening patch committed: raw media references excluded from public drone observation output, impossible confidence values rejected server-side, manual mission selection prefill fixed, and Observation Analyst Review mojibake cleaned up.
- Phase 25D-C local-only media attachment prototype implemented locally: metadata-only attachment records, `MEDIA_ATTACHMENTS_ENABLED=false` default gate, local private filesystem backend label, private-by-default frontend panel, and public-feed privacy filtering. No binary upload, media hosting, computer vision, scoring change, replay change, or autonomous flight behavior added.
- Phase 25D-D media attachment hardening implemented locally: stricter attachment metadata validation for path traversal, absolute paths, Windows drive-root paths, parent-directory references, executable/script filename extensions, unsupported enums, invalid checksums, impossible file sizes, malformed timestamps, and overlong summaries. No binary upload, cloud storage, external fetch, media analysis, scoring change, replay change, or flight-control behavior added.
- Phase 25E UAV operator research brief and compatibility matrix: operator-facing documentation covering manual consumer drone workflow, MAVLink read-only telemetry workflow, post-flight evidence workflow, agency/helicopter report workflow, compatibility matrix, operator questions, minimum field checklist, safety boundaries, and research questions for real UAV operators. Documentation-only phase; no code changes.
- Phase 25F UAV operator feedback intake implemented locally: research-only feedback records, `/api/v1/uav/operator-feedback` POST/GET/PATCH endpoints, frontend `/uav-feedback` submission page, public/private field filtering, enum and length validation, unsafe contact-reference rejection, public-summary contact leakage checks, secret-like text rejection, and no side effects on observations, sightings, warnings, public alerts, replay facts, surveillance feeds, scoring, drone operations, vendor SDKs, media upload, cloud storage, computer vision, or MAVLink command behavior.
- Phase 26A GSAF XLS intake and delta tracker implemented locally: local/manual `.csv`, `.xlsx`, and `.xls` importer, normalized internal staging JSON, stable source-field fingerprints, baseline delta reports, duplicate and malformed-row reporting, provisional behavioral hypotheses, and local data-folder ignore guardrails. Imported GSAF rows do not overwrite AI1SAD incidents, create warnings or alerts, alter scoring, modify replay outputs, create public feed entries, create drone observations, scrape upstream sources, or redistribute raw GSAF rows.
- Australian archival newspaper source-tracker planning added locally: metadata-first planning for Trove/National Library of Australia, state libraries, local newspapers, surf lifesaving histories, coroner/inquest references where accessible, fisheries/shark-control reports, court/inquest reporting, and maritime accident archives. No Trove API, scraping, bulk downloads, ingestion code, warning/scoring behavior, or replay output changes added.
- Vic Hislop corpus and case-claim archive planning added locally: source and claim metadata model for books, catalogue records, interviews, profiles, Shark Show-era records, shark capture records, and disputed case claims. Hislop sources are treated as historically important but not automatically authoritative; claims require corroboration, conflict tracking, controversy flags, and confidence scoring.
- Phase 26B AI1SAD Shark-Human Incident Registry Schema implemented locally: internal Pydantic-style service models for reviewed case records, source links, official/public species status, internal species hypotheses, species/size claims, retaliation-risk species-disclosure guardrails, behavioral hypotheses, source conflicts, public-safe output, and explicit no-side-effect reporting. No public registry endpoint, ingestion endpoint, persistence workflow, warning/alert/scoring/replay/feed/drone behavior, Trove scraping, or copyrighted article download added.
- Phase 26B follow-up first real-world registry seed case implemented locally: restricted Glenfield Beach / Mel Ismail 2026 source-linked registry data, with ABC News September 15 and September 18 reporting, 7NEWS, Geraldton Guardian, and news.com.au citations; species remains unconfirmed, surfboard/wetsuit DNA analysis is provenance-only, no internal species hypothesis is stored, behavior remains `unknown_insufficient_evidence`, and attempted predation/probe are provisional alternatives only.
- Phase 26C Australian Archival Newspaper Source Tracker implemented locally: manual metadata-only archival source records, JSON/CSV CLI import into `data/imports/archival_news/`, citation and rights-state preservation, OCR uncertainty, duplicate/reprint/later-retelling tracking, source conflicts, source confidence, registry `SourceLink` conversion, public-safe output, article-body/raw-OCR rejection, and explicit no-side-effect reporting. No Trove API, scraping, bulk downloads, article-body storage, public endpoint, warning/alert/scoring/replay/feed/drone behavior, provider adapter, or frontend dependency added.
- Local registry usability fix implemented: `AI1SAD_Registry.exe` opens a browser view generated from the real internal registry records, and successful archival imports open that view automatically. The viewer reads Mongo archival-source counts when configured but does not persist registry cases, expose an API route, or change model outputs.
- Backend dependency security floor updated locally: `fastapi>=0.133,<1.0` and `starlette>=1.3.1,<2.0` prevent fresh installs from resolving into the reported Starlette request-validation, denial-of-service, path-handling, and SSRF advisory ranges. The validated environment resolves `fastapi 0.141.1` and `starlette 1.7.0`; no application behavior, scoring, replay, provider, MongoDB, or frontend dependency changed.
- Sharks Happen source intake added locally: `864` substantive rows from Hal's supplied workbook are preserved as independent internal source claims, with `162` exact duplicate candidates, `435` likely candidates, `267` unmatched rows, and `8` rows involved in possible within-workbook repeats. All `864` records were upserted to `sharks_happen_sources`; the import summary was written to `sharks_happen_import_reports`. No rows were merged, rejected as false, promoted to registry incidents, exposed publicly, or used for warnings, alerts, scoring, replay, feeds, providers, or drone observations.
- GitHub wiki initialized and structured separately from the main application repo

## Active Safety Rules

- Do not frame outputs as attack probability
- Do not infer shark intent
- Do not tune weights to a single case
- Keep historic/static layers labeled baseline-only
- Do not fabricate unavailable signals
- Preserve strict timeline separation for replay case studies

## Current Known Gaps

- Tide-state adapter has static/offline baseline support; live ingestion not yet integrated
- Current-direction/speed adapter has static/offline baseline support; live ingestion not yet integrated
- Water clarity/turbidity adapter has static/offline baseline support; live ingestion not yet integrated
- Live surf-line/lifeguard observation ingestion is supported through the local console/API path when drone ingestion is enabled; broader provider-style ingestion remains future work
- Live sightings ingestion pipeline still limited
- Drone intake is vendor-neutral observation ingestion only; it does not provide aircraft control, image hosting, or computer-vision inference.
- Drone Operator Console media references are references only; image upload, media hosting remain future work (design documented in Phase 25D-B).
- Raw drone media references are private-by-default and excluded from public responses until future public-safe release rules exist.
- Analyst review fields are metadata-only annotations; AI1SAD does not fetch, host, or analyze media.
- Local media attachments are metadata-only and disabled by default; binary upload, public attachment release, authentication, malware scanning, EXIF/geotag stripping, and production upload hardening remain future work.
- MAVLink bridge is read-only telemetry-only; `.tlog` parsing and UDP live parsing remain future/reviewed work.
- UAV operator feedback is research/requirements input only; Phase 25G still needs a review dashboard and requirements prioritization workflow.
- GSAF rows remain staging-only upstream records; Phase 26B adds source-link schema foundations but no reviewed promotion workflow, public incident release path, or automatic public species confirmation.
- Official/public species status is separate from internal species hypotheses. Public-safe registry output suppresses speculative species attribution by default and whenever species-disclosure risk is moderate or high.
- Glenfield Beach 2026 registry seed data awaits any future official fisheries/DPIRD species or size determination. The September 18 ABC update still described DNA analysis from the damaged board and wetsuit as underway, so until reviewed evidence supports an update, the case stays unconfirmed with no internal species hypothesis and named-victim citation metadata suppressed from public-safe output.
- Archival newspaper source tracking is implemented locally as a metadata-only Phase 26C service foundation. Persistence, public endpoints, source connectors, OCR processing, article downloads, automated case promotion, and production reviewer workflows remain future work.
- Vic Hislop source lanes remain planning-only; local/manual metadata capture, controversy/corroboration review, source confidence, and behavioral-hypothesis review workflows still require a future phase before production registry use.
- Hawaii cohort expansion (10-20 strict timeline-separated cases) not yet complete
- WA carcass replay exposes the need for tide/current drift support before down-current corridor recommendations can become data-backed
- Greater Recife replay exposes missing Pernambuco regional-pack, reef-barrier, tide/current, turbidity, human-exposure, and monitoring-program ingestion support
- Michaelmas Island replay shows high WA spearfishing/offshore surveillance context even before post-incident signals, with missing live weather/ocean/sighting sources.
- Lovers Point replay shows carcass and closure surveillance context while drift direction remains unavailable until tide/current fixture support exists.
- Coogee Beach Sydney 2026 replay keeps strict pre-incident and quiet-day runs low, then documents post-incident closure, drone/helicopter aerial footage evidence, rescuer account, and aviation-restricted drone-review context without adding providers or invented live conditions. Probable white shark remains preliminary/source-attributed; same-individual link is unconfirmed. Possible blood plume is analyst visual assessment uncertainty.

## Next Planned Phase

- Phase 26D: Vic Hislop Corpus and Case-Claim Archive
- Planned follow-on: production persistence/public-release workflow review after source-lane foundations stabilize
- Planning details: see [NEXT_PHASE.md](NEXT_PHASE.md)

## Local Startup Instructions

From repo root:

- Double-click `start_ai1sad_demo.bat`, or run:
  - `start_ai1sad_demo.ps1`

Manual fallback:

- Backend:
  - `python3 -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`
  - Windows fallback: `F:\Python310\python.exe -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`
- Frontend:
  - `cd frontend`
  - `npm run dev -- --host 0.0.0.0 --port 5174`
- MkDocs:
  - `mkdocs serve --dev-addr 0.0.0.0:8001`

Stop scripts:

- `stop_ai1sad_demo.bat`
- `stop_ai1sad_demo.ps1`

## Local URLs

- Frontend: [http://localhost:5174](http://localhost:5174)
- FastAPI docs: [http://localhost:8000/docs](http://localhost:8000/docs)
- MkDocs: [http://localhost:8001](http://localhost:8001)

Note: FretTrack may occupy `5173`; AI1SAD runs on `5174`.

## Validation Counts (Latest Completed Commit)

- Phase 25B focused MAVLink bridge tests: `11 passed`
- Phase 25B focused drone-ingestion tests: `10 passed, 1 warning`
- Phase 25B focused Panama City replay tests: `3 passed`
- Phase 25B full backend tests: `253 passed, 3 warnings`
- Phase 25B MkDocs build: passed with the standard Material for MkDocs advisory banner
- Phase 25B secret scan on changed files: no credential values; variable/config names only for `AI1SAD_DRONE_API_KEY`
- Phase 25B prohibited-language scan: guardrail-only matches in docs

## Validation Counts (Latest Coogee Local Run)

- Focused replay tests: `45 passed`
- Replay-library tests: `4 passed, 3 warnings`
- Full backend tests: `255 passed, 3 warnings`
- MkDocs build: passed with the standard Material for MkDocs advisory banner
- JSON/SVG parse checks: passed for Coogee replay, factor summary, and heatmap artifacts
- Secret scan on changed files: no matches
- Prohibited-language scan on changed files: guardrail/test-only matches only
- Local environment note: `pydantic-core` was corrected to `2.46.4` to match installed `pydantic 2.13.4` before backend validation

## Validation Counts (Latest Dependency Security Maintenance)

- Starlette security floor: `starlette>=1.3.1,<2.0`; compatible FastAPI floor: `fastapi>=0.133,<1.0`
- Active environment: `fastapi 0.141.1`, `starlette 1.7.0`; `325 passed, 3 warnings`
- Minimum supported pair: `fastapi 0.133.0`, `starlette 1.3.1`; `325 passed, 4 warnings`
- Clean resolver dry run: passed; selected `fastapi 0.141.1` and `starlette 1.7.0`
- Targeted requirements audit: no Starlette advisory; unrelated `pytest 8.4.2` advisory remains for a separate pytest 9 compatibility review
- No backend route, scoring, replay, provider, MongoDB schema, frontend dependency, or public/private data boundary changed

Previous Vite security maintenance:

- GitHub Dependabot open alerts reviewed: `2` Vite alerts (`1 high`, `1 medium`)
- Patched package: `vite 7.3.3` -> `7.3.5`
- Separate `launch-editor` fix required: no; `npm ls launch-editor` is empty after the Vite patch
- Frontend tests: `5` files passed, `30` tests passed
- Frontend build: passed with Vite `7.3.5`
- Frontend audit high: `0` high or critical vulnerabilities; one low `@babel/core` advisory remains outside the Vite-alert scope
- Backend tests:
  - `python -m pytest -q` with system Python 3.14 failed during collection because `pymongo` was not installed in that interpreter
  - `F:\Python310\python.exe -m pytest -q` ran with `282 passed, 1 failed, 3 warnings`
  - Failing test: `tests/test_biological_events_provider.py::test_lovers_point_carcass_warning_is_bounded`
  - Failure was not patched because it is unrelated to the Vite dependency update and would require provider/replay/scoring work outside this maintenance scope
- MkDocs build: passed with the standard Material for MkDocs advisory banner
- README local link/image check: `54` checked, passed
- Secret scan on changed files: no credential matches
- Prohibited-language scan on changed files: no matches
- Git whitespace check: passed with CRLF normalization warnings only
- GitHub Dependabot API before commit/push: still reported alerts #5 and #6 open on the remote default branch; recheck after the patch is pushed

## Validation Counts (Previous Dependency Security Maintenance)

- GitHub Dependabot open alerts reviewed: `2` esbuild alerts (`1 high`, `1 low`)
- Patched package: `esbuild 0.27.7` -> `0.28.1` through a targeted frontend npm override
- Frontend tests: `3 passed`, `8 tests passed`
- Frontend build: passed with Vite `7.3.3`
- Frontend audit: `npm audit --audit-level=high` reported `0 vulnerabilities`
- Backend tests: `255 passed, 3 warnings`
- MkDocs build: passed with the standard Material for MkDocs advisory banner
- Secret scan on changed files: no credential values; documentation phrases and `js-tokens` package names only
- Prohibited-language scan on changed files: guardrail-only matches only

## Validation Counts (Post-Phase 25D Hardening Local Run)

- Focused drone observation ingestion tests: `23 passed, 1 warning`
- Full backend tests: `268 passed, 3 warnings`
- Frontend tests: `22 passed`
- Frontend build: passed
- Frontend npm audit high: `0 vulnerabilities`
- MkDocs build: passed
- Secret scan: no credential matches
- Prohibited-language scan: guardrail/disclaimer matches only
- Public output hardening: `media_reference`, `media_reference_type`, and `media_timestamp` excluded via `PUBLIC_DROP_FIELDS`
- Confidence validation: invalid `confidence` and `evidence_confidence` values now return 422; valid `0` and `1` boundaries accepted
- Frontend hardening: Analyst Review cards no longer render raw media references; manual mission fetch selects using fetched mission detail instead of stale state

## Validation Counts (Latest Phase 25D-C Local Run)

- Focused drone observation ingestion tests: `29 passed, 1 warning`
- Full backend tests: `274 passed, 3 warnings`
- Frontend tests: `4 files passed`, `25 tests passed`
- Frontend build: passed with Vite `7.3.3`
- Frontend npm audit high: `0 vulnerabilities`
- MkDocs build: passed with the standard Material for MkDocs advisory banner
- README local link/image check: `49` links/images checked; local targets exist
- Secret scan: no credential matches
- Prohibited-language scan: guardrail/disclaimer matches only
- Git whitespace check: passed with CRLF normalization warnings only
- Current implementation: metadata-only local attachment records, disabled by default behind `MEDIA_ATTACHMENTS_ENABLED`, no binary upload, no external media fetching, no computer vision, no public feed exposure, and no scoring/replay changes

## Validation Counts (Latest Phase 25D-D Local Run)

- Focused drone observation ingestion tests: `30 passed, 1 warning`
- Full backend tests: `275 passed, 3 warnings`
- Frontend tests: `4 files passed`, `26 tests passed`
- Frontend build: passed with Vite `7.3.3`
- Frontend npm audit high: `0 vulnerabilities`
- MkDocs build: passed with the standard Material for MkDocs advisory banner
- README local link/image check: `49` links/images checked; local targets exist
- Secret scan: no credential matches
- Prohibited-language scan: guardrail/disclaimer matches only
- Git whitespace check: passed with CRLF normalization warnings only
- Current implementation: hardened metadata validation only; no binary upload, cloud storage, external media fetching, computer vision, media-based species inference, sighting creation, public media exposure, scoring change, or replay change

## Validation Counts (Latest Phase 25D-A Local Run)

- Backend: PATCH endpoint for analyst review update, enum validation, private field filtering
- Frontend: AnalystReviewPanel component, submitObservationReview API client, mock data fixtures
- Analyst review fields: media_reference_type, analyst_review_status, review_outcome, evidence_confidence, analyst_notes_private (filtered from public output), public_review_summary
- enum validation: unsupported media_reference_type, analyst_review_status, review_outcome rejected with 422
- PATCH endpoint validates enum values server-side and rejects unsupported types
- `analyst_notes_private`, `analyst_reviewer_role`, `analyst_reviewed_at` excluded via PUBLIC_DROP_FIELDS
- Frontend private notes warning visible: "Analyst notes remain private and are never returned in public feed output."
- No computer vision, media upload/hosting, or autonomous flight control added

## Validation Counts (Latest Phase 25C Local Run)

- Frontend route added: `http://localhost:5174/drone-console`
- Backend changes: existing drone endpoints reused; `other` accepted as a generic bounded observation type
- Frontend tests: `4 passed`, `17 tests passed`
- Frontend build: passed with Vite `7.3.3`
- Frontend audit: `npm audit --audit-level=high` reported `0 vulnerabilities`
- Focused drone-ingestion tests: `11 passed, 1 warning`
- Focused MAVLink bridge tests: `11 passed`
- Focused Panama City replay tests: `3 passed`
- Full backend tests: `256 passed, 3 warnings`
- MkDocs build: passed with the standard Material for MkDocs advisory banner
- README link/image check: passed after skipping HTML tags/placeholders
- Secret scan on changed docs/code: no credential values; documentation phrases, placeholder config names, and existing test key strings only
- Prohibited-language scan on changed docs/code: required safety-copy and guardrail/test-only matches only

## Validation Counts (Latest Phase 25E Local Run)

- MkDocs build: passed (2.53s, known Material advisory only)
- README local link/image check: 66 checked, passed
- Secret scan: passed
- Prohibited-language scan: passed
- git whitespace check: passed (CRLF warnings only)
- No code changed: backend/frontend tests not required

## Validation Counts (Latest Phase 25F Local Run)

- Focused UAV feedback tests: `8 passed, 1 warning`
- Full backend tests: `283 passed, 3 warnings`
- Frontend tests: `5 files passed`, `30 tests passed`
- Frontend build: passed with Vite `7.3.3`
- Frontend npm audit high: `0 vulnerabilities`
- MkDocs build: passed with the standard Material for MkDocs advisory banner
- README local link/image check: `52` links/images checked; local targets exist
- Secret scan: no credential matches
- Prohibited-language scan: guardrail/disclaimer/test-only matches only
- Git whitespace check: passed with CRLF normalization warnings only
- Current implementation: research-only UAV operator feedback intake, private-by-default contact fields, public-safe output filtering, no observation/sighting/feed creation, no warnings or public alerts, no replay/scoring changes, no drone operations, no SDK integrations, no media upload, no cloud storage, no computer vision, and no MAVLink command behavior.

## Validation Counts (Latest Phase 26A Local Run)

- Focused GSAF importer tests: `13 passed, 1 warning`
- Full backend tests: `295 passed, 1 failed, 3 warnings`
- Known unrelated failing test: `tests/test_biological_events_provider.py::test_lovers_point_carcass_warning_is_bounded` (`biological_event_score` remains `0.0`); not patched because Phase 26A does not touch that provider, replay output, or scoring behavior.
- MkDocs build: passed with the standard Material for MkDocs advisory banner
- README local links/images check: `55` checked, passed
- Secret scan on changed files: no credential patterns matched
- Prohibited-language scan on changed files: guardrail/disclaimer matches only
- Git whitespace check: passed with CRLF normalization warnings only
- Local environment note: corrected `pydantic-core` from `2.47.0` to `2.46.4` in `F:\Python310` to match installed `pydantic 2.13.4` before validation.
- Current implementation: local/manual GSAF staging importer, source provenance preservation, stable row fingerprints, baseline delta reports, duplicate/malformed-row reporting, provisional behavior hypotheses, and no warnings, alerts, public feed entries, replay facts, scoring changes, drone observations, scraping, AI1SAD incident overwrites, or raw-row public redistribution.

## Validation Counts (Latest Archival Planning Docs Local Run)

- MkDocs build: passed with the standard Material for MkDocs advisory banner
- README local links/images check: `57` checked, passed
- Secret scan on changed files: no credential patterns matched
- Prohibited-language scan on changed files: guardrail/disclaimer matches only
- Git whitespace check: passed with CRLF normalization warnings only
- Backend/frontend tests: not required because this is documentation/schema planning only
- Current implementation: planning docs for Australian archival newspaper research and Vic Hislop source tracking, including copyright/rights guardrails, metadata-first capture, source confidence, conflict tracking, provisional behavioral-hypothesis review, and no scraping, Trove API use, ingestion code, scoring changes, replay changes, public-feed changes, or raw article-body redistribution.

## Validation Counts (Lovers Point Backend Freshness Fix)

- Root cause: Lovers Point replay/test scoring used current wall-clock time for biological-event freshness instead of the scenario timestamp, making the 2026-06-03 carcass fixture age out after the 14-day freshness window.
- Fix: `calculate_warning` accepts an optional evaluation timestamp and replay/surveillance replay paths pass scenario time through to biological-event freshness scoring. Default live/API behavior still uses current wall-clock time.
- Focused Lovers Point test: `1 passed`
- Biological events provider tests: `13 passed`
- Full backend tests: `296 passed, 3 warnings`
- MkDocs build: passed with the standard Material for MkDocs advisory banner
- README local links/images check: `55` checked, passed
- Secret scan on changed files: no credential patterns matched
- Prohibited-language scan on changed files: guardrail/disclaimer matches only
- Git whitespace check: passed with CRLF normalization warnings only
- Replay outputs: not regenerated or modified
- Fixture dates: unchanged

## Validation Counts (Latest Phase 26B Local Run)

- Focused incident registry tests: `13 passed`
- Full backend tests: `309 passed, 3 warnings`
- MkDocs build: passed with the standard Material for MkDocs advisory banner
- README local links/images check: `58` checked, passed
- Secret scan on changed files: no credential patterns matched
- Prohibited-language scan on changed files: guardrail/disclaimer/test-only matches only
- Git whitespace check: passed with CRLF normalization warnings only
- Current implementation: internal shark-human incident registry schema/service foundations, source-link model for GSAF/archival/Hislop evidence lanes, official/public species status, internal species hypotheses, retaliation-risk species-disclosure guardrails, behavioral-hypothesis confidence rules, source-conflict tracking, public-safe output helper, and no warning, alert, public-feed, replay, scoring, drone-observation, provider-adapter, Trove, API-ingestion, or copyrighted-article-download side effects.

## Validation Counts (Latest Glenfield Registry Case Local Run)

- Focused incident registry tests: `15 passed`
- Full backend tests: `311 passed, 4 warnings`
- MkDocs build: passed with the standard Material for MkDocs advisory banner
- README local links/images check: `58` checked, passed
- Secret scan on changed files: no credential patterns matched
- Prohibited-language scan on changed files: guardrail/source-title/disclaimer matches only
- Git whitespace check: passed with CRLF normalization warnings only
- Local environment note: corrected `pydantic-core` from `2.49.0` to `2.46.5` in `F:\Python310` to match installed `pydantic 2.13.5` before validation.
- Current implementation: one restricted source-linked real-world registry seed case for Glenfield Beach / Mel Ismail 2026; September 18 ABC reporting still leaves DNA species analysis unresolved, with no official species identification, no internal species hypothesis, no selected predatory primary behavior, no mistaken-identity default, no shark-intent claim, no warning, alert, public-feed, replay, scoring, drone-observation, provider-adapter, fixture-date, frontend-dependency, or public speculative species-attribution changes.

## Validation Counts (Latest Phase 26C Local Run)

- Focused archival tracker tests: `12 passed`
- Focused incident registry and local viewer tests: `17 passed`
- Full backend tests: `325 passed, 3 warnings`
- Frontend tests/build: `30 passed`; production build passed
- MkDocs build: passed with the standard Material for MkDocs advisory banner
- README local links/images check: `56` checked, passed
- Secret scan on changed files: no credential patterns matched
- Prohibited-language scan on changed files: guardrail/disclaimer matches only
- Git whitespace check: passed with CRLF normalization warnings only
- Current implementation: local/manual metadata-only Australian archival source tracker, JSON/CSV CLI import into ignored local staging/report files, Windows `.bat`/`.exe` launchers with secure Mongo credential prompting, opt-in internal Mongo persistence for accepted records and sanitized reports, registry source-link conversion, public-safe output, duplicate/reprint/conflict metadata, article-body/raw-OCR rejection, and no Trove API, scraping, bulk download, warning, alert, public-feed, replay, scoring, drone-observation, provider-adapter, fixture-date, frontend-dependency, public endpoint, or copyrighted article redistribution changes.

## Validation Counts (Sharks Happen Source Addition)

- Supplied workbook records imported: `864`
- Cross-source duplicate comparison: `162` exact candidates, `435` likely candidates, `267` unmatched
- Possible within-workbook repeat rows: `8`
- MongoDB persistence: `864` records upserted to `sharks_happen_sources`; `1` report inserted into `sharks_happen_import_reports`
- Focused source/registry/archival/viewer tests: `34 passed`
- Full backend tests: `330 passed, 2 warnings`
- MkDocs build: passed with the standard Material for MkDocs advisory banner
- README local links/images check: `59` checked, `0` missing
- Secret scan: no credential patterns matched
- Prohibited-language scan: guardrail/disclaimer statements only
- Git whitespace check: passed with CRLF normalization warnings only
- Target full working-version launch date: September 7, 2026
- No warning, alert, scoring, replay, public-feed, provider, drone, frontend dependency, or public registry behavior changed. No source rows were automatically merged or promoted.

## Validation Counts (Latest Coogee Media Evidence Update)

- Focused replay tests: pending
- Replay-library tests: pending
- Full backend tests: pending
- MkDocs build: pending
- JSON/SVG parse checks: pending
- Secret scan: pending
- Prohibited-language scan: pending

## Current Review Item

- Phase 26C Australian Archival Newspaper Source Tracker awaiting review.
- Adds `app/services/archival_news_tracker.py` with local/manual metadata-only archival records, JSON/CSV CLI import, staging/report writers, opt-in internal Mongo persistence, rights/OCR/source confidence state, duplicate/reprint/conflict metadata, source-link conversion, public-safe output, and no-side-effect helpers.
- Adds `run_archival_news_import.bat`, `run_archival_news_import.ps1`, `run_archival_news_import.exe`, and `build_archival_news_import_exe.ps1` for a Windows local importer workflow with optional secure Mongo credential prompts.
- Adds `app/services/incident_registry_viewer.py`, `AI1SAD_Registry.exe`, and `build_ai1sad_registry_exe.ps1` for a visible local-only registry view; a successful importer run opens it automatically unless `--no-viewer` is supplied.
- Adds `tests/test_archival_news_tracker.py` with focused coverage for metadata preservation, JSON/CSV import, CLI exit status, Mongo persistence, article-body rejection, blocked scraping/API capture methods, public/private filtering, registry `SourceLink` integration, duplicate/reprint tracking, conflict summaries, and no scoring/replay/feed/drone side effects.
- Updates README, current data sources, schema docs, incident-registry docs, Australian archival tracker docs, project status, and next-phase handoff.
- This phase does not add public archival endpoints, public ingestion endpoints, scoring changes, replay artifact changes, provider adapter changes, frontend dependency changes, warning/alert/feed/drone side effects, Trove scraping, Trove API use, species inference, raw source publication, raw OCR storage, or copyrighted article-body downloads. Mongo persistence is internal, opt-in, and metadata/report-only.
- Review gate: do not stage or commit until reviewed; do not begin Phase 26D implementation.

## Recent Important Commits

- `6524cfb` Add Glenfield Beach registry seed case
- `03eb198` Remove Ko-fi funding link
- `402cdfd` Add shark-human incident registry schema
- `6a20a49` Anchor biological event freshness to replay time
- `6354a20` Add archival source planning docs
- `e8f85f0` Add UAV operator research brief and compatibility matrix
- `fe5b230` Harden local media attachment metadata validation
- `1996b0a` Add AI1SAD repository agent instructions
- `bc6c5c9` Add local media attachment metadata prototype
- `5ec0881` Harden drone observation privacy and validation
- `837a8cd` Patch Dependabot security alerts
- `fe63fe0` Add Coogee Beach Sydney replay case study
- `f737cd1` Add read-only MAVLink telemetry bridge
- `53ebbf1` Update README featured replay preview
- `3b1f267` Refresh GitHub README with current AI1SAD status
- `6a9e864` Add NSA Panama City drone-observation replay case study
- `5e38e09` Add vendor-neutral drone observation intake MVP
- `2f9c305` Add Michaelmas Island and Lovers Point replay case studies
- `10d4dd6` Add Hawaii water clarity and turbidity adapter
- `3ece14a` Add paired Recife shark-incident replay case study
- `1fcdf62` Add Greater Recife paired replay case study
- `c50441a` Add Hawaii tide and current context adapter
- `363c359` Patch frontend Vitest security advisory
- `a03cc7b` Add Plumpudding Beach whale-carcass replay case study
- `02b7138` Fix replay sighting evaluation against scenario timestamps
- `ce1373a` Add durable project status and next-phase handoff
- `e880846` Add Hawaii habitat mapping adapter
- `5d5aa79` Add Hawaii signal gap analysis
- `941416c` Add Cromwells Beach Hawaii replay case study
- `9e3d112` Add bounded kelp forest habitat signal layer
- `a9a8542` Harden public API query handling and error metadata
- `3f6ce69` Fix frontend live-data trust and replay selection handling
- `ba6d3df` Integrate AI1SAD brand assets across platform
- `90e540e` Add one-click local demo launcher
- `5b5937a` Phase 25D-A: metadata-only analyst review fields for observations
- `c4f12bd` Clarify consumer drone app compatibility
