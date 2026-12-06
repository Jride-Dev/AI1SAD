# Current Condition Data Sources

The [Handkerchief Beach registry case](SHARK_HUMAN_INCIDENT_REGISTRY.md#handkerchief-beach-new-south-wales-case) uses NSW Police for the incident response, ABC News for the NSW fisheries surfboard assessment, and a separate named-beach map reference for approximate globe placement.

## Incident Globe Projection

The 1990-2026 Incident Globe is a derived, scrubbed presentation projection rather than a new upstream authority. It combines canonical records and their duplicate source attribution from `complete_incidents_scrubbed.sqlite`, validated contextual geocode-cache matches, reviewed exact matches from the private Sharks Happen lane, and reviewed registry cases explicitly approved for public visibility. Likely Sharks Happen matches remain separate, and restricted registry cases remain excluded.

The current build has `4,090` records: `2,704` mapped and `1,386` unresolved. Mapped records comprise `531` source coordinates, `1,776` contextual CSV2GEO coordinates keyed by location, region, and country, `396` reviewed GeoNames contextual coordinates, and one reviewed named-beach centroid from a public registry case. Every unresolved record remains available through the public-safe Unmapped Incidents explorer with active decade/outcome/provocation filtering, source-recorded country and region grouping, search, location-resolution labels, and source infographics. The 1990-1999 layer contributes `691` records: `452` mapped and `239` unresolved. CSV2GEO results must have at least `0.75` relevance, fall inside the stated country, and lie within `25 km` of the Natural Earth coastline. GeoNames results require country agreement, supplied-region corroboration, exact or tightly bounded fuzzy name matching, an allowed place/coastal feature, ambiguity rejection, and a feature-specific `5`, `10`, or `25 km` coastline limit. GeoNames data is used under CC BY 4.0. The build excludes `205` explicit invalid/no-shark-involvement rows and retains `323` rejected unreviewed location-only cache entries off-map. This prevents ambiguous names such as Chatham Island, Portland, North Beach, Black Point, and Buffels Bay from borrowing unrelated coordinates. Source-provided coordinates are unchanged. Provoked/Unprovoked and outcome values remain source-derived, with `unknown` and `conflicted` states preserved. See [Incident Globe](INCIDENT_GLOBE.md).

Phase 3B adds a warning-data pipeline that aggregates current-condition signals. This creates a warning score, not an individual-outcome forecast.

## Reliable Automated Sources

- Open-Meteo: active no-key hourly rainfall, air temperature, and wind-speed lookback for warning and alert evaluation. See [Open-Meteo Provider](OPEN_METEO_PROVIDER.md).
- NOAA/NWS: active no-key U.S. weather-alert provider for flood, thunderstorm, rip-current, coastal flood, high surf, and marine warning context. Outside-U.S. coordinates return `not_applicable`. See [NOAA/NWS Provider](NOAA_NWS_PROVIDER.md).
- NOAA CoastWatch SST adapter: offline/test-first adapter for mocked or pre-fetched sea-surface temperature and SST anomaly records. Live ERDDAP networking is not enabled yet. See [SST Provider Adapter](SST_PROVIDER.md).
- Biological events adapter: static/manual/offline ecological signals for carcass, fish-kill, baitfish, pinniped, turtle, and reef/prey context. No news, social-media, agency-feed, or paid-provider scraping is enabled. See [Biological Events Provider](BIOLOGICAL_EVENTS_PROVIDER.md).
- Vessel and fishing adapter: static/manual/offline vessel, fishing, pier, marina, spearfishing, dive-boat, and liveaboard context. No Global Fishing Watch, AIS, MarineTraffic, scraping, or paid APIs are enabled. See [Vessel And Fishing Provider](VESSEL_FISHING_PROVIDER.md).
- Kelp forest adapter: static/manual/offline kelp presence, density, edge habitat, prey overlap, and white shark kelp-context signals. No live canopy API, satellite feed, map scraping, or paid habitat provider is enabled. See [Kelp Forest Provider](KELP_FOREST_PROVIDER.md).
- Hawaii habitat adapter: static/manual/offline benthic and nearshore structure baseline context (reef-channel, reef-edge, shallow reef, hardbottom, sandy-bottom, and visibility context) with retained historic source dates. No live GIS scraping or runtime external habitat calls are enabled. See [Hawaii Habitat Provider](HAWAII_HABITAT_PROVIDER.md).
- Hawaii tide/current adapter: static/manual/offline tide-window, nearshore-current, channel-flow, and tidal-exchange baseline context. PacIOOS South Shore Oahu ROMS is the preferred future source, with PacIOOS Oahu ROMS, PacIOOS Main Hawaiian Islands ROMS, and NOAA CO-OPS as fallback/supporting candidates. No live ocean-model or station calls are enabled. See [Hawaii Tide And Current Provider](HAWAII_TIDE_CURRENT_PROVIDER.md).
- Hawaii water clarity adapter: static/manual/offline water-clarity, turbidity, sediment/runoff visibility, and surf-zone visibility baseline context. NOAA CoastWatch, PacIOOS water-quality products, Hawaii beach water-quality datasets, and reviewed runoff notes are source candidates for later pre-fetched ingestion. No live water-quality, ocean-color, camera, or scraping calls are enabled. See [Hawaii Water Clarity Provider](HAWAII_WATER_CLARITY_PROVIDER.md).
- GSAF local import and delta tracker: manually downloaded Global Shark Attack File `.csv`, `.xlsx`, or `.xls` files can be read into internal AI1SAD staging JSON with source provenance, stable fingerprints, duplicate detection, and baseline delta reports. GSAF remains an upstream source, not the final AI1SAD incident model. Imported rows do not create warnings, alerts, replay facts, public feed entries, drone observations, scoring changes, or public raw-row redistribution. Behavioral candidates are provisional hypotheses and do not default to mistaken identity. See [GSAF Import And Delta Tracking](GSAF_IMPORT_AND_DELTA_TRACKING.md).
- Sharks Happen source intake: Hal's privately supplied `Sharks Happen Stats.xlsx` is stored as an independent, attributed source lane rather than being subordinated to GSAF. The current import preserves `864` substantive rows and compares them with the existing normalized source database, producing `162` exact candidates, `435` likely candidates, `267` unmatched rows, and `8` rows involved in possible within-workbook repeats. These are review candidates only: no row is automatically merged, promoted into the incident registry, made public, or used by warning, scoring, replay, alert, feed, or drone systems. Blank fatality and species values remain unknown. See [Sharks Happen Source Intake](SHARKS_HAPPEN_SOURCE.md).
- Shark-human incident registry: Phase 26B schema/service foundations for reviewed AI1SAD case records linked to upstream source rows, citations, archival metadata, future Vic Hislop corpus claims, source conflicts, official/public species status, internal species hypotheses, retaliation-risk species-disclosure guardrails, behavioral hypotheses, confidence labels, public-safe summaries, and private analyst notes. The registry includes the restricted September 14, 2026 Glenfield Beach case and the public-safe October 20, 2026 Orient Beach, South Africa fatality, supported by Reuters, Associated Press, TimesLIVE, and a reviewed OpenStreetMap named-beach centroid. The Orient Beach case records a fatal recovered-body outcome, leaves provocation and behavior unknown, and publishes no species identification. Restricted cases remain excluded from the globe. The registry does not add public ingestion endpoints, warning/alert creation, replay artifacts, scoring changes, public feed entries, drone observations, provider adapters, public speculative species attribution, or scraping. See [Shark-Human Incident Registry](SHARK_HUMAN_INCIDENT_REGISTRY.md).
- Australian archival source tracker: local/manual metadata-only capture for Australian archival newspapers, Trove/National Library of Australia references, state library collections, surf lifesaving records, coroner/inquest references where legally accessible, government fisheries/shark-control reports, court/inquest reporting, maritime accident archives, and regional newspaper archives. Phase 26C captures citations, rights notes, OCR uncertainty, duplicate/reprint context, source conflicts, source confidence, and registry source-link metadata before any case promotion. It includes a local JSON/CSV importer for manually prepared metadata files under `data/imports/archival_news/`, Windows `.bat`/`.exe` launchers with optional Mongo credential prompting, and opt-in internal MongoDB persistence for accepted records and sanitized import reports. It does not scrape Trove or other archive pages, use the Trove API, bulk-download article bodies, store full article text, redistribute copyrighted article content, expose public archival endpoints, create warnings or alerts, alter scoring, modify replay artifacts, create public feed entries, or create drone observations. See [Australian Archival News Tracker](AUSTRALIAN_ARCHIVAL_NEWS_TRACKER.md).
- Planned Vic Hislop corpus lane: future local/manual metadata and claim tracking for `Vic Hislop Shark Man`, catalogue records, interviews, profiles, Shark Show-era records, media appearances, shark capture records, and case claims. Hislop sources are historically important but not automatically authoritative; claims require corroboration, conflict tracking, controversy flags, and confidence scoring before any incident-registry or behavioral-hypothesis use. See [Vic Hislop Corpus Archive](VIC_HISLOP_CORPUS_ARCHIVE.md).
- Drone observation intake and operator console: vendor-neutral mission, telemetry, and observation records from human-operated coastal-surveillance drones and coastal observers. Phase 25C adds a local console for human-entered observations and provenance labels. Phase 25D-A adds metadata-only analyst review fields. Phase 25D-C adds a disabled-by-default, local-only, metadata-only attachment prototype for private evidence records. It does not add DJI, flight-control, image-hosting, computer-vision dependency, autonomous aircraft behavior, media-fetching capabilities, cloud storage, public media exposure, or binary upload. See [Drone Observation Ingestion](DRONE_OBSERVATION_INGESTION.md), [Drone Operator Console](DRONE_OPERATOR_CONSOLE.md), [Observation Analyst Review](OBSERVATION_ANALYST_REVIEW.md), [Local Media Attachment Prototype](LOCAL_MEDIA_ATTACHMENT_PROTOTYPE.md), and [Media Attachment Storage Design](MEDIA_ATTACHMENT_STORAGE_DESIGN.md).
- UAV operator feedback intake: research-only field requirements and workflow notes from UAV operators, lifeguards, coastal authorities, researchers, and agency teams. Feedback does not create sightings, warnings, alerts, replay facts, surveillance feed entries, or scoring changes. See [UAV Operator Feedback Intake](UAV_OPERATOR_FEEDBACK_INTAKE.md).
- Greater Recife replay inputs: the Piedade / Boa Viagem case study uses source-attributed incident records and existing replay fields only. Recife tide, current, turbidity, rainfall, SST, human-exposure, telemetry, and regional-pack sources remain missing or future candidates. See [Recife Signal Gap Analysis](RECIFE_SIGNAL_GAP_ANALYSIS.md).
- Active-event replay inputs: the Michaelmas Island and Lovers Point case studies use source-attributed active-event records, existing replay fields, static regional packs, and existing biological/kelp context only. They do not add live scraping, providers, or invented tide, current, drift, weather, turbidity, or sighting values.
- Replay-time biological-event freshness: strict replay evaluation uses the scenario timestamp for carcass/fish-kill freshness checks, while live/default warning calls continue to use current wall-clock time. This is a replay-stability fix, not a new provider or data-source lane.
- Coogee Beach Sydney replay inputs: the 2026 Coogee case study uses source-attributed incident, closure, drone/helicopter aerial footage evidence, rescuer account, and aviation-restricted drone-response context in replay artifacts. The strict pre-incident and quiet-day runs exclude all post-incident media evidence, closure, drone response, shark size, and species metadata. Probable white shark is preliminary/source-attributed; same-individual link remains unconfirmed. Possible blood plume is analyst visual assessment uncertainty, not confirmed fact. No NSW tide, current, visibility, weather, or sighting values are invented.

## Limited Or Uncertain Sources

- Copernicus Marine: useful for ocean products, but requires product selection and credentials.
- Global Fishing Watch: useful for vessel/fishing activity proxies, but requires API access and careful interpretation.
- News/event search: useful for whale carcass, stranding, baitfish bloom, or prey event discovery, but noisy and incomplete.
- Human exposure adapter: static/offline beach exposure profiles for crowding, weekends, holidays, tourist seasons, parking pressure, and regional beach-use patterns. No live scraping or paid crowd APIs are enabled. See [Human Exposure Provider](HUMAN_EXPOSURE_PROVIDER.md).

## Biological Event Limitations

Biological events can be high-signal but sparse:

- Whale carcass reports may be delayed or removed quickly.
- Marine strandings may not imply nearshore shark presence.
- Baitfish/prey signals can be local and short-lived.
- Fish-kill and carcass signals can be operationally important, but must be reviewed and expire quickly.
- Turtle, pinniped, migration, or nesting context is lower-impact background context unless paired with other signals.
- Stale biological events expire from scoring.
- Manual events must be reviewed before being marked public.

Case-study biological events may carry carcass-specific metadata when source-attributed, including distance to shore, reported sighting/log times, residue/removal status, last verification time, and provisional taxonomy fields. Provisional whale taxonomy, such as `Kogia sp.` context in the Plumpudding Beach 2026 replay, is stored as unverified context and is not treated as an official species identification.

## Provider Freshness

Provider ingestion is tracked separately from public warning responses:

- `provider_runs`: successful ingestion attempts, record counts, timing, and provider metadata.
- `provider_failures`: failed provider attempts, exception summaries, timestamps, and retry context.
- `provider_health`: latest provider status, including `last_success`, `records_ingested`, and `status`.

When observations are stale or missing, the warning engine lowers confidence and adds the source to `missing_data_sources`. It does not silently assume normal conditions.

`use_open_meteo=true` on warning or alert-evaluation routes fetches live Open-Meteo data, normalizes it into Signal-shaped weather records, updates provider health, and uses the live rainfall value when computing the warning score.

`use_noaa_nws=true` on warning or alert-evaluation routes fetches live NOAA/NWS U.S. alerts, normalizes them into Signal-shaped weather-alert records, updates provider health, and uses relevant alert context when computing the warning score.

Phase 5 also normalizes provider outputs into the generic `signals` collection. Signals carry `signal_type`, species context when known, location, timestamp, expiration, confidence, provider source, freshness, relevance, and public/private visibility. Warning and surveillance engines can consume active public signals alongside legacy observation collections.

Provider modules now live under `app/providers/`. Paid, key-restricted, or policy-sensitive providers are clean placeholder interfaces until credentials, terms, and review rules are ready.

## Warning Snapshot Cache

`warning_snapshots` stores public warning payloads behind a cache key derived from location, radius, lookback window, month, and river-mouth distance. Snapshots expire via `expires_at` and a MongoDB TTL index.

Default cache lifetime is region-aware:

- 30 minutes for fast-changing coastal/tourist regions such as Florida, Hawaii, and Red Sea profiles.
- 45 minutes for Australia profiles.
- 60 minutes for broader/default profiles.

Callers can bypass cache during QA with `bypass_cache=true`.

## Event Intelligence Collections

The event layer is intentionally deterministic and evidence-tracked. Event collections include:

- `biological_events`
- `marine_incidents`
- `shipping_events`
- `fish_kill_reports`
- `carcass_reports`
- `beach_closures`

Future records should include confidence labels such as `official`, `verified`, `community_report`, `news_only`, or `unconfirmed`.

## Warning Score, Not Individual-Outcome Forecasting

The warning engine estimates current encounter conditions from available signals:

- rainfall/runoff
- river mouth proximity
- sea surface temperature and anomaly
- fishing/vessel activity
- biological events
- human exposure
- kelp forest habitat context
- water clarity/turbidity visibility context
- regional seasonal multipliers

The warning score does not forecast individual outcomes. It is not a safety guarantee and should not replace official beach, lifeguard, weather, wildlife, or emergency guidance.

The project deliberately starts with deterministic, explainable rules. A Bayesian/statistical layer may come later, and any ML ensemble belongs after the data contracts, source freshness, and explainability layer are stable.

Provider API keys and external-provider configuration must stay in `.env` or deployment secrets only.

## Hawaii Signal Coverage Notes

The Cromwell's Beach 2026 replay documented a strict timeline-separated Hawaii pre-incident gap profile where surveillance remained low before later warning ingestion.

Primary Hawaii improvement priorities are signal-coverage expansions, not score-weight tuning:

- live sightings ingestion with strict source timestamps
- surf-line/lifeguard observation ingestion
- tide/current context
- live water clarity/turbidity ingestion beyond static baselines
- higher-resolution reef-channel habitat mapping
- Hawaii time-of-day exposure profiles

See [Hawaii Signal Gap Analysis](HAWAII_SIGNAL_GAP_ANALYSIS.md) for the full matrix and implementation roadmap.
