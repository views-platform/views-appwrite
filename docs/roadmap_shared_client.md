# Roadmap — the shared Appwrite client (**trigger T3 fired 2026-11-17; Phase 1 activated**)

> **This is a plan, not a description.** Nothing below exists yet. There is no `src/`, no
> `pyproject.toml`, no package to install. Every class, module and migration phase here is
> proposed work.
>
> **The deferral ended on 2026-11-17.** Trigger **T3** — *"a bug fix that must be applied to both
> copies… a silent upload failure discovered in one copy and must be fixed in both"* — fired when
> Appwrite 1.8's TablesDB rename was found in views-crafdapi, fixed there, and left owed in four
> other repositories. The operator activated Phase 1 the same day. See **Decision Log #12**, which
> also says plainly which parts of the plan below are now out of date. **Read #12 before Phase 1,
> and read it before trusting any cost estimate on this page.**
>
> **Moved out of `README.md` on 2026-08-13.** It was 731 of that file's 807 lines — so the front
> page of a public contract repo was, in the main, an implementation plan for a package with no
> plan to exist, while the artifacts five repositories actually depend on got a single table.
> The plan is good and stays ready-to-execute (Decision Log #10); it simply is not the front door.

## Before you act on any of this — four things have changed since it was written

1. **The trigger is not what §Triggers below says.** The operator ruled on 2026-08-02
   (views-appwrite#23) that extraction is reconsidered when **three consumer APIs** exist —
   views-faoapi, views-crafdapi and **views-publicapi** — not when three *copies* of the client
   exist. `views-publicapi` does not exist. See **Decision Log #11**. **That ruling concerns T1
   only** — #11 says so in its own last line — so T2 and T3 stand as written, and **T3 is what
   fired** (Decision Log #12).

2. **views-faoapi has already decomposed its monolith.** This document proposes extracting
   `managers/appwrite.py` (~2,000 lines) and splitting it into modules. That file is now a
   package — `managers/appwrite/` ships `auth.py`, `config.py`, `constants.py`, `file_cache.py`,
   `manager.py`, `metadata.py`, `provisioning.py`, `results.py`, `sdk_compat.py`. **Phase 1's
   central task has substantially been done in someone else's repo**, which changes the cost
   estimate below and should be re-read before it is trusted.

3. **`SessionAuth` is gone platform-wide** and must not be reintroduced — views-pipeline-core
   deleted it (#344), which closed seam contract §9 O3 and drove registry v1.5.1.

4. **The package design below is for a library, and the decision is a service.** §"What This
   Package Contains" lists modules a consumer would import — `client`, `storage`, `metadata`,
   `cache`, `compat`, `datastore`, `auth`. ADR-012 decides a program nobody installs, reached over
   HTTP, and the operator has confirmed that form repeatedly. Read those module lists as a
   **catalogue of what the gateway must cover**, not as an import surface.

   **Its internal shape was decided on 2026-11-29** and is recorded as a dated entry in ADR-012:
   two layers, following Feathers ch. 15. The HTTP routes speak VIEWS' words — audiences and runs —
   and a thin skin inside mirrors the Appwrite SDK and is the only code that imports it. Routes
   shaped like the vendor's own API would be its vocabulary republished over HTTP, which is what the
   whole effort exists to stop.

## Current posture

**Stated once, in [`README.md`](../README.md#current-posture).** It is not repeated here.

This section previously carried its own copy, and within hours of the split the two had already
drifted: the README said *six repositories* and *pinned tag*; this copy still said *five* and
*pinned commit*. A fact in two places is a fact that must agree, with nothing checking that it does
— **C-53's shape**, produced while relocating a document rather than while writing one.

The short version, so this page is readable on its own: **contract home live; code activated
2026-11-17, not yet written.** The trigger that un-parked it is **T3**, recorded at Decision Log
**#12**.
---

## Table of Contents

0. **[Phase 1 as activated, 2026-11-17](#phase-1-as-activated-2026-11-17)** — read this before §7
1. [Motivation](#motivation)
2. [What This Package Contains](#what-this-package-contains)
3. [What This Package Does NOT Contain](#what-this-package-does-not-contain)
4. [Current Duplication Map](#current-duplication-map)
5. [Dependency Graph: Before and After](#dependency-graph-before-and-after)
6. [Package Design](#package-design)
7. [Migration Plan](#migration-plan)
   - 7.1 [Phase 1: Extract and Publish](#phase-1-extract-and-publish)
   - 7.2 [Phase 2: Migrate views-faoapi](#phase-2-migrate-views-faoapi)
   - 7.3 [Phase 3: Migrate views-pipeline-core](#phase-3-migrate-views-pipeline-core)
   - 7.4 [Phase 4: Migrate views-postprocessing](#phase-4-migrate-views-postprocessing)
8. [SDK Compatibility](#sdk-compatibility)
9. [Testing Strategy](#testing-strategy)
10. [Risks and Things to Be Mindful Of](#risks-and-things-to-be-mindful-of)
11. [Decision Log](#decision-log)


## Phase 1 as activated, 2026-11-17

**This section supersedes §7.1's sequencing and cost, not its design.** It exists because the plan
below was written for two consumers, one SDK generation and no live incident, and all three have
changed. Decision Log **#12** records the activation; this is what to actually do.

### What is different from §7.1's assumptions

| §7.1 assumed | Today, checked 2026-11-17 |
|---|---|
| two consumers, one of them transitive | **five repositories import the `appwrite` SDK directly** — 21 files: views-crafdapi 5, views-faoapi 5, views-pipeline-core 7, views-postprocessing 2, views-models 2 (views-appwrite#184) |
| extracting faoapi's ~2,000-line `managers/appwrite.py` is the central task | faoapi already decomposed it into a package of nine modules. **Phase 1's hardest task was done in someone else's repo**, and `managers/appwrite/` is the reference shape to copy, not the thing to extract |
| "neither copy is broken" | one upstream rename is **blocking a delivery** (views-postprocessing#327) and must be applied five times |
| the migration order follows repo size | the order now follows **who is already moving** |

### The order, and the reason for it

**Step 0 — do not block the narrow fix. views-pipeline-core migrates its 31 Databases call sites
to TablesDB first, in its own repo, with no reference to this package.** WET-before-DRY is this
repo's own recorded position (Decision Log #11: do not design an abstraction from examples you have
not observed), and the CRAF'd delivery is waiting on it. Phase 1 then extracts code that is already
correct, instead of extracting a bug and distributing it. Nobody waits for views-appwrite.

> **Step 0 is filed, 2026-11-18:** views-pipeline-core epic
> [views-pipeline-core#599](https://github.com/views-platform/views-pipeline-core/issues/599),
> stories #600–#609, checklist #610. Its first story (#600) is a **live read-only check** —
> does TablesDB accept `pipeline-core-writer`, and do rows written through the old API appear
> through the new one with the same ids and count — and it is **waiting on the operator**, because
> pipeline-core's sessions neither hold nor run the production key. Nothing downstream of it starts
> until it has an answer, here included.
>
> Three facts from that epic are inputs to Step 1 and are recorded on #188: the reply envelope to
> callers **stays** `{"documents": …, "total": …}` (so the rename does not reach consumers); the
> 401/404/empty-result split is their story #603; and views-models reaches into
> `provisioner.databases` directly, their story #607 — a consumer touching a producer's internals,
> which is one of the seams Phase 1 is meant to remove.

**Step 1 — observe the surface before designing it.** The inventory already exists and was built by
the repos that own the calls: views-pipeline-core counted 31 Databases API calls across
`modules/appwrite/file.py` (11, the delivery path), `provisioning.py` (17), the audit package (2)
and `tools/wipe_fao_shelf.py` (1); views-crafdapi enumerated its own in #201. **Phase 1's surface is
the intersection of what the five repos actually call — not a wrapper over the SDK.** The expected
shape, to be confirmed against the inventory rather than assumed: list files, read a file, upload a
file, list and write metadata rows, and the auth/config seam.

**Step 2 — build it here, with the substrate facts already paid for.** Seam contract **§8** is the
specification nobody else has: scope generations and which one authorises, asynchronous attribute
creation returning before an attribute is usable, the index-key size ceiling and its page-size
precondition, `description ≤ 255`, and the SDK's parsed-dict return. Those cost this platform four
separate incidents to learn. A shared client that does not encode them is not worth extracting.

**Step 3 — migrate one repository at a time, smallest first.** views-postprocessing (2 files, and
mostly transitive already) or views-crafdapi (5 files, just touched, so the code is fresh in a
session's hands) before views-pipeline-core (7 files, 31 call sites, the producer). views-models'
`podrun` (2 files) is a leaf and can go whenever.

### The gate on every step, and it is not negotiable

**Each migration proves itself with a live call before it merges, not with a trace.** This is seam
contract §8's standing rule and this platform has now paid for it three times: two independent
source traces predicted the wrong scope vocabulary in October and both were wrong; a `200` with
`total=0` was indistinguishable from a refused request until views-models C-114 measured it; and a
key issued after Appwrite 1.8 is refused by the endpoints the code calls. **A shared client makes
this worse before it makes it better** — one wrong assumption now reaches five repositories instead
of one. That is the cost of extraction, stated here rather than discovered later.

### What is explicitly NOT in Phase 1

- **No key handling, no console actions, no secret values.** Seam contract §5 and §9 keep issuance
  with the operator; a shared client reads a secret from its caller and never sources one.
- **No provisioning in the first release.** `provisioning.py` is 17 of the 31 calls and it is the
  part that creates tables, columns and indexes — the privileges §5.5 exists to keep away from
  long-running processes. It is a later phase with its own argument.
- **No new obligation on any consumer.** Nothing in Phase 1 moves `obliges_consumers_since`. A repo
  adopts the package when it chooses to; until then it keeps its own copy and nothing reddens.

---

## Motivation

**Four** repos in the VIEWS platform carry Appwrite client code today. File counts read
2026-08-13; the original text said three, before views-crafdapi was cut:

| Repo | Role | Appwrite code |
|------|------|---------------|
| `views-pipeline-core` | Uploads predictions to the public forecast store | `modules/appwrite/file.py` (~3,000 lines), `modules/datastore/datastore.py` (~550 lines) |
| `views-faoapi` | Downloads predictions from the UNFAO bucket and serves them via HTTP | **`managers/appwrite/` — a PACKAGE, not a file.** Ships `auth.py`, `config.py`, `constants.py`, `file_cache.py`, `manager.py`, `metadata.py`, `provisioning.py`, `results.py`, `sdk_compat.py` (7 files import the SDK) |
| `views-crafdapi` | The second consumer API, cut 2026-08-01 from faoapi | its own copy of the client (8 files import the SDK) |
| `views-postprocessing` | Reads from the public forecast bucket, transforms data, writes to the UNFAO bucket | Uses `views-pipeline-core`'s classes directly |

> **⚠ The central premise below is overtaken.** This document proposes extracting faoapi's
> monolith and *splitting it into modules*. **faoapi already did that.** `managers/appwrite/` now
> ships almost exactly the module structure §Package Design proposes — `auth.py`, `config.py`,
> `metadata.py`, `file_cache.py`, `sdk_compat.py`, `results.py`, `provisioning.py`. Phase 1's
> central task has substantially been done in someone else's repo. **Re-cost this plan before
> executing it**; what remains is relocation and de-domaining, not decomposition.

The problem is that `views-faoapi` was deliberately decoupled from `views-pipeline-core` (to avoid pulling in the entire God-repo as a dependency), so its Appwrite client was copy-pasted and evolved independently. The two implementations are now ~90% identical in structure but differ in:

- SDK compatibility layer (`views-faoapi` handles both Appwrite SDK 13 and 14+; `views-pipeline-core` targets SDK 13 only)
- Naming (`AppWriteFileManager` vs `AppWriteFileModule`, `PredictionStoreManager` vs `DatastoreModule`, `PredictionMetadata` vs `FileMetadata`)
- Bug fixes applied to one but not the other (the `_as_dict` guard for SDK 14 only exists in `views-faoapi`)

This situation will get worse: we plan to clone `views-faoapi` to build consumer APIs for other stakeholders (the next is named **views-publicapi** — operator ruling, Decision Log #11). Each clone would carry its own copy of the Appwrite client. A bug fix or SDK upgrade would need to be applied N times.

`views-appwrite` solves this by being the single source of truth for "how to talk to Appwrite." Every consumer API and the pipeline itself depend on this one package. Changes propagate by bumping a version number, not by copy-pasting across repos.

---

## What This Package Contains

Everything that is about **talking to Appwrite** and nothing else. Concretely:

### Core client (`views_appwrite.client`)

- **`AppwriteConfig`** -- Frozen dataclass holding connection settings: endpoint, project_id, credentials, auth_method, bucket/collection/database IDs, cache TTL, timeout. This is the single configuration object every consumer constructs.
- **`AppwriteClient`** -- Thin wrapper around the Appwrite SDK `Client`. Handles authentication (API key or session), SDK version detection, and timeout configuration. All SDK calls go through this.
- **`OperationResult`** -- Standardised return type for every operation: `success`, `data`, `error`, `code`. Already exists in both repos with identical structure.

### Storage (`views_appwrite.storage`)

- **`StorageManager`** -- File upload, download, deletion, listing. Wraps `appwrite.services.storage.Storage`. Handles:
  - Upload with automatic deduplication via file hashing
  - Download with streaming to disk
  - Bucket creation on first upload (auto-provision)
  - File listing with pagination

### Metadata (`views_appwrite.metadata`)

- **`MetadataManager`** -- CRUD operations on the metadata database/collection that tracks file attributes (fileId, bucketId, filename, loa, category, targets, etc.). Handles:
  - Database and collection auto-creation with retry logic
  - Attribute schema creation (string, integer, enum attributes) with conflict handling
  - Document search with filters and pagination
  - Metadata updates and deletions

### Cache (`views_appwrite.cache`)

- **`CacheManager`** -- Local disk cache with TTL-based validation. Handles:
  - Cache directory management per bucket
  - TTL expiry checks
  - Remote timestamp comparison (is the cached file still current?)
  - Cache invalidation and cleanup

### SDK compatibility (`views_appwrite.compat`)

- **`_as_dict()`** -- Normalises Appwrite SDK responses across versions (dict in SDK 13, Pydantic models in SDK 14+). This is the bug fix that currently only exists in `views-faoapi`.
- **`_get()`** -- Attribute-or-key access that works with dicts, Pydantic models, and SimpleNamespace. Handles `$`-prefixed keys (Appwrite aliases like `$id`, `$createdAt`).

### High-level facade (`views_appwrite.datastore`)

- **`DatastoreManager`** -- The "PredictionStoreManager"/"DatastoreModule" equivalent. Composes `StorageManager`, `MetadataManager`, and `CacheManager` into the interface consumers actually use:
  - `upload(file, filename, metadata)` -- upload file + store metadata
  - `download(file_id, save_path, use_cache)` -- download with caching
  - `get_latest(filters)` -- find newest file matching metadata filters
  - `search(filters)` -- search by metadata
  - `delete(file_id)` -- delete file + metadata
  - `list_all()` -- list everything in the bucket

### Auth (`views_appwrite.auth`)

- **`AuthManager`** (ABC), **`ApiKeyAuth`** -- Pluggable authentication strategies.

  > **`SessionAuth` is deliberately absent.** It was listed here until 2026-08-13. views-pipeline-core
  > **deleted the class** (their #344); the only occurrences left on their `main` are two tests
  > asserting its absence. That deletion closed seam contract **§9 O3** and drove registry **v1.5.1**,
  > which removed this repo's dangling citation of it. An email+password carrier is not a tier on
  > this seam (§5.2), and a future shared client must not reintroduce one.

---

## What This Package Does NOT Contain

The boundary is critical. This package must remain a **generic Appwrite client** that knows nothing about VIEWS domain logic. If it starts accumulating domain concepts, it becomes a second God-repo.

Specifically, `views-appwrite` does **not** contain:

- **Data transformation or postprocessing logic** -- No DataFrame manipulation, no GAUL mapping, no HDI-MAP calculations. That stays in `views-faoapi`, `views-postprocessing`, etc.
- **API endpoint definitions** -- No FastAPI routes, no HTTP serving logic. That stays in consumer APIs.
- **Pipeline orchestration** -- No model training, no ensemble management, no run types. That stays in `views-pipeline-core`.
- **Domain-specific metadata schemas** -- The `DatastoreManager` accepts a plain `Dict[str, Any]` for metadata. It does not enforce that metadata must have `loa`, `targets`, `category`, etc. Metadata validation is the consumer's job. (The `PredictionMetadata` / `FileMetadata` classes that enforce these fields stay in the consumer repos.)
- **ModelPathManager** -- The current `AppwriteConfig` takes a `path_manager` field used for cache directory resolution. `views-appwrite` should accept an optional `cache_dir: Path` instead. If consumers want to derive that from their path manager, they pass `path_manager.cache / "appwrite"`. The path manager itself is a pipeline-core concept and does not belong here.
- **Environment variable loading** -- This package does not call `os.getenv()` or `load_dotenv()`. The consumer constructs `AppwriteConfig` with values it obtained however it likes. This keeps the package testable and avoids hidden coupling to `.env` file layouts.
- **Prediction-specific terminology** -- No "predictions", no "forecasts", no "PredictionStore". The vocabulary is generic: files, metadata, buckets, collections. Consumer repos wrap `DatastoreManager` with their own domain-specific names if they want to.

---

## Current Duplication Map

The table below shows what exists today and where the code should live after migration.

### Low-level Appwrite client (file operations, auth, caching, metadata)

| Concept | `views-pipeline-core` | `views-faoapi` | `views-appwrite` target |
|---------|----------------------|----------------|------------------------|
| SDK client wrapper | `modules/appwrite/file.py` (3,047 lines) | `managers/appwrite.py` (2,000 lines) | `views_appwrite.client` + `views_appwrite.storage` + `views_appwrite.metadata` + `views_appwrite.cache` + `views_appwrite.auth` |
| Config dataclass | `AppwriteConfig` in `file.py` | `AppwriteConfig` in `appwrite.py` | `views_appwrite.client.AppwriteConfig` |
| Result type | `OperationResult` in `file.py` | `OperationResult` in `appwrite.py` | `views_appwrite.client.OperationResult` |
| Auth managers | `AuthManager`, `ApiKeyAuth` in `file.py` — **`SessionAuth` deleted 2026-08 (their #344)** | `AuthManager`, `ApiKeyAuth` in `managers/appwrite/auth.py` | `views_appwrite.auth` — **API key only** |
| Cache manager | `CacheManager` in `file.py` | `CacheManager` in `appwrite.py` | `views_appwrite.cache.CacheManager` |
| Metadata handler | `AppwriteMetadataHandler` in `file.py` | `AppwriteMetadataHandler` in `appwrite.py` | `views_appwrite.metadata.MetadataManager` |
| SDK compat layer | Does not exist (SDK 13 only) | `_as_dict()`, `_get()` in `appwrite.py` | `views_appwrite.compat` |

### High-level datastore (upload/download/search predictions)

| Concept | `views-pipeline-core` | `views-faoapi` | After migration |
|---------|----------------------|----------------|-----------------|
| Datastore facade | `DatastoreModule` in `modules/datastore/datastore.py` (703 lines) | `PredictionStoreManager` in `managers/prediction.py` (383 lines) | `views_appwrite.datastore.DatastoreManager` (generic); consumer repos keep thin wrappers with domain vocabulary |
| File metadata model | `FileMetadata` in `file.py` | `FileMetadata` in `appwrite.py` | `views_appwrite.metadata.FileMetadata` (generic, no domain fields) |
| Prediction metadata | `FileMetadata` (overloaded with domain fields) | `PredictionMetadata` in `prediction.py` | Stays in consumer repos -- not part of `views-appwrite` |

### Divergences to reconcile

| Area | `views-pipeline-core` | `views-faoapi` | Resolution |
|------|----------------------|----------------|------------|
| SDK version support | SDK 13 only | SDK 13 + 14+ via `_as_dict`/`_get` | Adopt `views-faoapi`'s compat layer |
| Class naming | `AppWriteFileModule` | `AppWriteFileManager` | New name: `AppwriteClient` (no camelCase "Write") |
| Timeout config | Not configurable | `timeout_seconds` and `connect_timeout_seconds` in config | Include both in `AppwriteConfig` |
| Saver protocol | `PredictionSaver` Protocol + `AppwriteSaver`, `NpzSaver`, `LocalParquetSaver` | Does not exist | Stays in `views-pipeline-core` -- these are pipeline concepts, not Appwrite concepts |
| ModelPathManager coupling | `path_manager` field on `AppwriteConfig` | Same field, different import path | Replace with `cache_dir: Optional[Path]` |

---

## Dependency Graph: Before and After

### Before (current state)

```
views-models (orchestrator)
├── views-postprocessing
│   └── views-pipeline-core  ←── Appwrite client (copy A: 3,750 lines)
│       └── appwrite SDK
└── views-faoapi             ←── Appwrite client (copy B: 2,383 lines)
    └── appwrite SDK
```

`views-faoapi` and `views-pipeline-core` are independent (no import path between them), which is correct. But they each maintain their own Appwrite client, which drifts.

When we clone `views-faoapi` for new consumer APIs, each clone carries copy B:

```
views-faoapi         ←── copy B
views-publicapi   ←── copy B'
views-publicapi       ←── copy B''
```

### After (target state)

```
views-appwrite                    ←── single Appwrite client
├── appwrite SDK (only external dependency)
└── (nothing else from the platform)

views-pipeline-core
├── views-appwrite               ←── depends DOWN
└── (pipeline-specific code: savers, model paths, orchestration)

views-faoapi
├── views-appwrite               ←── depends DOWN
└── (FAO-specific code: GAUL mapping, HDI-MAP, API endpoints)

views-publicapi
├── views-appwrite               ←── depends DOWN
└── (WB-specific code)

views-postprocessing
├── views-pipeline-core          ←── unchanged
└── (implicitly gets views-appwrite via pipeline-core)
```

Key properties:
- **DAG**: `views-appwrite` depends on nothing in the platform. Dependencies only flow downward.
- **Stable dependency**: `views-appwrite` changes infrequently (Appwrite SDK upgrades, bug fixes). Consumer APIs change often (new endpoints, new data levels). Unstable depends on stable.
- **No transitive coupling**: `views-faoapi` and `views-pipeline-core` remain independent of each other. They share a library, not a dependency on each other.

---

## Package Design

### Directory structure

```
views-appwrite/
├── pyproject.toml              # hatchling build, minimal deps
├── README.md                   # this file
├── src/
│   └── views_appwrite/
│       ├── __init__.py         # re-exports: AppwriteConfig, DatastoreManager, OperationResult
│       ├── client.py           # AppwriteConfig, AppwriteClient (SDK wrapper)
│       ├── storage.py          # StorageManager (upload, download, delete, list)
│       ├── metadata.py         # MetadataManager, FileMetadata (database/collection CRUD)
│       ├── cache.py            # CacheManager (disk cache with TTL)
│       ├── auth.py             # AuthManager ABC, ApiKeyAuth  (no SessionAuth -- §5.2)
│       ├── compat.py           # _as_dict(), _get() -- SDK 13/14+ normalisation
│       └── datastore.py        # DatastoreManager (high-level facade)
└── tests/
    ├── test_compat.py          # SDK normalisation unit tests
    ├── test_cache.py           # Cache TTL and validation tests
    ├── test_storage.py         # Storage operations (mocked SDK)
    ├── test_metadata.py        # Metadata CRUD (mocked SDK)
    ├── test_datastore.py       # Facade integration (mocked SDK)
    └── test_integration.py     # Live Appwrite tests (requires credentials, skipped in CI)
```

### Dependencies

```toml
[project]
dependencies = [
    "appwrite>=5.0.0",          # Appwrite Python SDK
]

[project.optional-dependencies]
dev = [
    "pytest",
    "pytest-cov",
    "ruff",
]
```

That's it. No pandas, no numpy, no FastAPI, no pipeline-core. The package is a pure Appwrite client. Consumers bring their own data libraries.

The one exception: `DatastoreManager.download()` returns raw bytes (or writes to a file path). If a consumer wants a DataFrame, they call `pd.read_parquet(io.BytesIO(result.data["file_bytes"]))` themselves -- exactly as `views-postprocessing` already does today.

### Public API surface

The package exposes a small, stable API. Everything else is internal.

```python
# What consumers import:
from views_appwrite import AppwriteConfig, DatastoreManager, OperationResult

# Construct config (consumer provides all values -- no hidden env vars).
#
# The values below are PLACEHOLDERS. Real coordinates come from the canonical
# registry -- docs/ADRs/platform/coordinate_registry.toml, governed by
# the seam contract -- read at a pinned tag and passed in explicitly. Never copy
# a coordinate out of this example, out of a .env, or out of a dataclass
# default. Credentials come from the operator-issued key for your tier
# (read / write-object / provision), never from this file.
config = AppwriteConfig(
    endpoint=registry["connection"]["APPWRITE_ENDPOINT"],        # e.g. https://<region>.cloud.appwrite.io/v1
    project_id=registry["connection"]["APPWRITE_DATASTORE_PROJECT_ID"],
    credentials=api_key,                                         # from the environment slot; never hardcoded
    bucket_id="<bucket-id-from-registry>",
    collection_id="<collection-id-from-registry>",
    database_id="<database-id-from-registry>",
    cache_dir=Path("/tmp/appwrite_cache"),                       # behavioral: local, never a cross-repo agreement
)

# Use the facade
store = DatastoreManager(config)
result = store.upload(file_path, filename="predictions.parquet", metadata={...})
latest = store.get_latest(filters={"category": "forecast"})
data   = store.download(file_id="abc123", save_path="/tmp/out.parquet")
```

### Design principle: no opinions about metadata

The current `PredictionMetadata` (in `views-faoapi`) enforces that metadata must have `loa`, `name`, `type`, `targets`, `category`. The current `FileMetadata` (in `views-pipeline-core`) has a different set of required fields.

`views-appwrite` does not enforce any metadata schema. It accepts `Dict[str, Any]` and passes it through to the Appwrite database. Schema validation is the consumer's responsibility.

This means:
- `views-faoapi` keeps its `PredictionMetadata` class and validates before calling `store.upload()`
- `views-pipeline-core` keeps its `FileMetadata` class and validates before calling `store.upload()`
- A future `views-publicapi` can define its own metadata schema
- `views-appwrite` never needs to change when a consumer adds a metadata field

---

## Migration Plan

### Phase 1: Extract and Publish

**Goal:** A working `views-appwrite` package on GitHub that can be pip-installed.

**Steps:**

1. **Scaffold the package** with `pyproject.toml` (hatchling), `src/views_appwrite/` layout, and this README.

2. **Start from `views-faoapi`'s `appwrite.py`** as the base, since it has the SDK 13/14 compat layer and the `_as_dict`/`_get` fixes that `views-pipeline-core` lacks. Copy it into `src/views_appwrite/` and decompose the monolith into the module structure defined in [Package Design](#package-design):
   - Extract `_as_dict()`, `_get()` into `compat.py`
   - Extract `AuthManager`, `ApiKeyAuth` into `auth.py` — **not** `SessionAuth`; the carrier was excised platform-wide and §9 O3 closed on that excision
   - Extract `CacheManager` into `cache.py`
   - Extract `AppwriteMetadataHandler` into `metadata.py`
   - Extract file upload/download/delete into `storage.py`
   - Extract `AppwriteConfig`, `OperationResult`, client init into `client.py`
   - Build `DatastoreManager` in `datastore.py` from `PredictionStoreManager`'s structure

3. **Remove domain coupling:**
   - Replace `from views_faoapi.managers.model import ModelPathManager` with `cache_dir: Optional[Path]`
   - Remove `PredictionMetadata` (stays in consumer repos)
   - Rename classes to generic names (see duplication map)
   - Remove any `os.getenv()` calls

4. **Write tests** against the decomposed modules. Unit tests mock the Appwrite SDK. One integration test file connects to a real Appwrite instance (skipped unless `APPWRITE_TEST_ENDPOINT` is set).

5. **Publish to GitHub** as `views-platform/views-appwrite` (org decided 2026-06-12; repository created). Tag `v0.1.0`. Consumers can install via `pip install git+https://github.com/views-platform/views-appwrite.git@v0.1.0`.

**Deliverable:** `pip install views-appwrite` works. The package passes its own test suite. No other repos are modified yet.

### Phase 2: Migrate views-faoapi

**Goal:** `views-faoapi` depends on `views-appwrite` instead of its own `managers/appwrite.py`.

**Why this repo first:** We control it directly, the API is in shadow deployment (low operational risk), and it was the source of the extracted code, so compatibility is highest.

**Steps:**

1. **Add dependency** to `views-faoapi`'s `pyproject.toml`:
   ```toml
   dependencies = [
       "views-appwrite @ git+https://github.com/views-platform/views-appwrite.git@v0.1.0",
       # ... existing deps
   ]
   ```

2. **Update imports in `managers/prediction.py`:**
   ```python
   # Before:
   from views_faoapi.managers.appwrite import AppwriteConfig, AppWriteFileManager, OperationResult

   # After:
   from views_appwrite import AppwriteConfig, DatastoreManager, OperationResult
   ```

3. **Rewrite `PredictionStoreManager`** to be a thin wrapper around `DatastoreManager`:
   ```python
   class PredictionStoreManager:
       def __init__(self, config: AppwriteConfig):
           self._store = DatastoreManager(config)

       def upload_predictions(self, file, filename, **metadata_fields):
           metadata = PredictionMetadata(**metadata_fields).to_dict()
           return self._store.upload(file, filename, metadata)

       def get_latest_file_id(self, filters):
           return self._store.get_latest(filters)
       # ... etc
   ```
   `PredictionMetadata` stays in this file -- it's domain validation, not Appwrite logic.

4. **Delete `managers/appwrite.py`** (2,000 lines removed). This is the big payoff.

5. **Update `managers/api.py`** -- the API manager constructs `AppwriteConfig`. Change the import path. The config fields are the same, so the constructor call should be unchanged.

6. **Run the existing test suite** (`test_integration_appwrite.py`, `test_appwrite_manager.py`, `test_datastore_manager.py`). These tests exercise the full upload/download/search path and will catch any regression.

7. **Test on Hetzner** -- deploy the updated `views-faoapi` to the shadow server and verify the API serves data correctly from `unfao_bucket`.

**Deliverable:** `views-faoapi` has ~2,000 fewer lines of Appwrite code. Its test suite passes. The live API works.

**Mindful of:**
- The `_as_dict()` and `_get()` compat functions are used throughout `managers/api.py` (in `_get_latest_dataframe` and the format-guessing cascade). After deleting `appwrite.py`, these must be imported from `views_appwrite.compat` instead. Search for all `from views_faoapi.managers.appwrite import` to catch every import site.
- The `AppwriteConfig` field `path_manager` is used in `views-faoapi` to derive cache paths. After migration, the consumer must pass `cache_dir=path_manager.cache / "appwrite"` explicitly.

### Phase 3: Migrate views-pipeline-core

**Goal:** `views-pipeline-core` depends on `views-appwrite` instead of its own `modules/appwrite/file.py`.

**Why this repo second:** It has a different maintainer (the pipeline-core author), so this phase requires coordination. The migration is also more complex because pipeline-core has additional abstractions (`PredictionSaver` protocol, `AppwriteSaver`, `NpzSaver`, etc.) layered on top of the Appwrite client.

**Steps:**

1. **Add dependency** to `views-pipeline-core`'s build config (poetry or hatchling, depending on what they use):
   ```
   views-appwrite @ git+https://github.com/views-platform/views-appwrite.git@v0.1.0
   ```

2. **Update `modules/datastore/datastore.py`:**
   - Replace `from views_pipeline_core.modules.appwrite.file import AppwriteConfig, AppWriteFileModule, OperationResult`
   - With `from views_appwrite import AppwriteConfig, DatastoreManager, OperationResult`
   - `DatastoreModule` becomes a thin domain wrapper, or is replaced entirely by `DatastoreManager` if the interface is close enough.

3. **Update `managers/prediction/savers.py`:**
   - `AppwriteSaver` currently wraps `DatastoreModule.upload_data()`. After migration, it wraps `DatastoreManager.upload()`.
   - The `PredictionSaver` protocol, `NpzSaver`, `LocalParquetSaver`, `ViewsForecastsSaver` are pipeline concepts and stay in pipeline-core unchanged.

4. **Update `configs/prediction_store.py`:**
   - This file currently validates Appwrite env vars at import time and constructs `AppwriteConfig`. It should now import `AppwriteConfig` from `views_appwrite` instead of from `modules.appwrite.file`.

5. **Deprecate but don't delete `modules/appwrite/file.py` immediately:**
   - Other code in pipeline-core may import from it. Grep for all import sites first.
   - Add a deprecation shim: `from views_appwrite import *  # deprecated: import from views_appwrite directly`
   - Remove the shim in a follow-up release once all internal references are updated.

6. **Run pipeline-core's test suite** and any downstream integration tests.

**Deliverable:** `views-pipeline-core` delegates all Appwrite operations to `views-appwrite`. Its own Appwrite module is deprecated. The `PredictionSaver` protocol and saver implementations remain in pipeline-core.

**Mindful of:**
- **The pipeline-core author must be involved.** This is their repo. Present the migration as: "your code now has a cleaner dependency, and SDK upgrades happen in one place." Don't frame it as "your code was wrong."
- **`AppwriteConfig` field differences.** Pipeline-core's `AppwriteConfig` has `timeout_seconds` but not `connect_timeout_seconds`. The `views-appwrite` version should be a superset. Check that no pipeline-core code depends on fields that are removed or renamed.
- **`ModelPathManager` coupling.** Pipeline-core's `AppwriteConfig` takes `path_manager: ModelPathManager`. The migrated version takes `cache_dir: Optional[Path]`. Every call site constructing `AppwriteConfig` must be updated to pass `cache_dir=path_manager.cache_dir / "appwrite"` or similar.
- **Graceful degradation in `AppwriteSaver`.** This saver catches all exceptions and logs instead of raising (a deliberate design choice -- see D-10 in the risk register). This behavior is preserved: `AppwriteSaver` wraps `DatastoreManager`, and if `DatastoreManager.upload()` raises, `AppwriteSaver.save()` catches it. No change to the graceful-degradation contract.

### Phase 4: Migrate views-postprocessing

**Goal:** `views-postprocessing` works correctly after pipeline-core's migration to `views-appwrite`.

**Why this is the easiest phase:** `views-postprocessing` does not import Appwrite classes directly. It imports `AppwriteConfig` and `DatastoreModule` from `views-pipeline-core`. So if Phase 3 is done cleanly (with deprecation shims or updated exports), `views-postprocessing` may need zero changes.

**Steps:**

1. **Check import paths in `unfao/managers/unfao.py`:**
   ```python
   # Current:
   from views_pipeline_core.modules.appwrite.file import AppwriteConfig
   from views_pipeline_core.modules.datastore import DatastoreModule
   ```
   If pipeline-core's deprecation shim re-exports these names, this code works unchanged.

2. **If pipeline-core removes the shim** (in a later release), update to:
   ```python
   from views_appwrite import AppwriteConfig, DatastoreManager
   ```
   And update `DatastoreModule(...)` calls to `DatastoreManager(...)`.

3. **Add `views-appwrite` as a direct dependency** of `views-postprocessing` only if it imports from `views_appwrite` directly. If it continues to import through `views-pipeline-core`, no new dependency is needed (though an explicit dependency is cleaner).

4. **Test the full postprocessing pipeline:**
   - Read from `prod_forecasts` bucket (via pipeline-core's `DatastoreModule` / `DatastoreManager`)
   - Transform (append GAUL metadata)
   - Write to `unfao_bucket`
   - Verify `views-faoapi` can read the written data

**Deliverable:** The full data pipeline (postprocessing → Appwrite → API) works end-to-end with `views-appwrite` as the shared client.

**Mindful of:**
- `views-postprocessing` constructs two separate `AppwriteConfig` objects in `unfao.py`: one for reading from `prod_forecasts` and one for writing to `unfao_bucket`. Both must use the same `AppwriteConfig` class. After migration, this is guaranteed because there's only one source.
- The commented-out config blocks in `unfao.py` (lines 93-117) reference experimental bucket IDs (`APPWRITE_UNFAO_FORECASTS_BUCKET_ID`). These can be cleaned up during migration but are not blocking.

---

## SDK Compatibility

> **⚠ Known stale (2026-06-12):** this section predates reality — the Appwrite Python SDK is at major **20** on PyPI, `views-faoapi` pins `appwrite==19.2.0` exactly per its ADR-019 (2026-05-29), and SDK 19.2 deprecates `databases.list_documents()` (5 call sites slated for extraction into `MetadataManager`). Do **not** copy the `>=5.0.0` pin below. See risk register C-17; full reconciliation deferred until the in-flight work on adjacent repos settles.

The Appwrite Python SDK had a breaking change between versions 13 and 14:

| Aspect | SDK 13 (and earlier) | SDK 14+ |
|--------|---------------------|---------|
| Response type | Plain `dict` | Pydantic `BaseModel` subclasses |
| Access pattern | `response["$id"]` | `response.id` (attribute) or `response.to_dict()["$id"]` |
| Nested data | Flat dict with all fields | `_data`-bearing models nest fields under `.data` |

`views-faoapi` already solved this with `_as_dict()` and `_get()` (lines 31-72 of `managers/appwrite.py`). `views-pipeline-core` did not -- it only works with SDK 13.

`views-appwrite` adopts the `views-faoapi` solution in `compat.py` and applies it consistently everywhere. This means:

1. **`views-appwrite` works with both SDK 13 and SDK 14+** out of the box.
2. When the platform eventually standardises on SDK 14+, the compat layer can be simplified but the public API doesn't change.
3. Consumers never interact with raw SDK response objects. They get `OperationResult` (which contains plain dicts in `.data`).

### Pinning strategy

`pyproject.toml` should use a broad pin: `appwrite>=5.0.0`. The compat layer handles SDK differences at runtime. Consumers who need a specific SDK version can pin it in their own `pyproject.toml` and `views-appwrite` will adapt.

If a future SDK version introduces further breaking changes to the response model, the fix goes into `compat.py` once and all consumers get it.

---

## Testing Strategy

### Unit tests (run in CI, no credentials needed)

Mock the Appwrite SDK at the `Client`/`Storage`/`Databases` boundary. Test that:

- `_as_dict()` normalises SDK 13 dicts, SDK 14 Pydantic models, and SimpleNamespace objects identically
- `_get()` handles `$`-prefixed keys, regular keys, and missing keys across all response types
- `CacheManager` respects TTL, detects stale timestamps, and cleans up expired entries
- `StorageManager` retries bucket creation on `storage_bucket_not_found`
- `MetadataManager` handles attribute creation retries, pagination, and filter construction
- `DatastoreManager.get_latest()` sorts by `$createdAt` descending and returns the first match
- `AppwriteConfig.__post_init__()` normalises `auth_method` strings to enums and derives `bucket_name`/`database_name` defaults

### Contract tests (run against both repos during migration)

During Phases 2 and 3, the existing test suites in `views-faoapi` and `views-pipeline-core` serve as contract tests. They verify that `views-appwrite` is a drop-in replacement:

- `views-faoapi`: `test_integration_appwrite.py`, `test_appwrite_manager.py`, `test_datastore_manager.py`, `test_sdk_compat.py`
- `views-pipeline-core`: `tests/test_modules/test_appwrite.py`

If these tests pass with `views-appwrite` as the backend, the migration is correct.

### Integration tests (run manually, require Appwrite credentials)

A single `test_integration.py` that connects to a real Appwrite instance and exercises the full lifecycle:

1. Create a test bucket
2. Upload a file with metadata
3. Search by metadata filters
4. Download the file (verify content matches)
5. Download again (verify cache hit)
6. Update metadata
7. Delete the file and metadata
8. Verify bucket is clean

Skipped in CI via `@pytest.mark.skipif(not os.getenv("APPWRITE_TEST_ENDPOINT"))`. Run manually before releases.

> **⚠ BLOCKED (2026-07-28, þing-01):** the integration lifecycle described above **must not be run
> today.** the seam contract §7 **forbids integration tests against the production project**, and
> þing-01 established as settled fact (sáttmál S23, five seats testifying) that **no non-production
> Appwrite project exists**. Until the operator creates one (issue #9), the only permitted live
> check is **read-only** preflight validation. This section describes the intended Phase-1 strategy,
> not a runnable procedure.

**Isolation rule:** `APPWRITE_TEST_ENDPOINT` must reference a dedicated test project — never the production project. The Phase-1 integration-test fixture must refuse to run against the production project ID (risk register C-21) — a prohibition in prose is not a fixture that refuses, so the guard is still owed; it is deferred with the scaffold (issue #8).

### End-to-end test (run manually after full migration)

The ultimate test is the data pipeline:
1. Postprocessor writes to `unfao_bucket` via `views-pipeline-core` → `views-appwrite`
2. FAO API reads from `unfao_bucket` via `views-faoapi` → `views-appwrite`
3. API serves correct data to an HTTP client

This test is run manually on the Hetzner server after Phase 4.

---

## Risks and Things to Be Mindful Of

### R1: Behaviour divergence during extraction

The two Appwrite clients are ~90% identical but not 100%. During extraction, we must decide which behaviour to keep when they differ. Known divergences:

| Behaviour | `views-pipeline-core` | `views-faoapi` | Decision |
|-----------|----------------------|----------------|----------|
| SDK compat | SDK 13 only | SDK 13 + 14+ | Keep faoapi's (broader) |
| Timeout config | Not configurable | Configurable | Keep faoapi's |
| `upload_data` vs `upload_predictions` | `upload_data` accepts DataFrame directly | `upload_predictions` raises `NotImplementedError` for DataFrame | Keep the `NotImplementedError` for now -- direct DataFrame upload is a footgun (serialisation format is implicit) |
| Duplicate file detection | SHA-256 hash check, configurable overwrite | Same | No divergence |
| Error on missing bucket | Raises | Auto-creates then retries | Keep auto-create (faoapi's behaviour) |

**Mitigation:** Before extracting, write a diff of the two files' public methods and settle every divergence explicitly. Document each decision in the Decision Log below.

### R2: Import path breakage across repos

Changing import paths (`from views_pipeline_core.modules.appwrite.file import ...` → `from views_appwrite import ...`) touches many files. If a repo has scattered imports, some may be missed.

**Mitigation:** Use `grep -rn "from views_pipeline_core.modules.appwrite" .` and `grep -rn "from views_faoapi.managers.appwrite" .` before and after migration to verify zero remaining references.

### R3: Pipeline-core maintainer resistance

The pipeline-core author has a different development style and may resist the dependency. They may prefer to keep their own copy.

**Mitigation:** Frame as a benefit to them: they get SDK 14 compatibility for free, they get bug fixes from the faoapi side, and they don't have to maintain 3,000 lines of Appwrite client code. If they refuse, `views-appwrite` still works for all consumer APIs -- pipeline-core can be migrated later.

### R4: Version pinning coordination

When `views-appwrite` releases a new version, all consumers must bump. If one consumer pins an old version, they miss fixes. If the new version has breaking changes, consumers break.

**Mitigation:** Semantic versioning. Breaking changes = major version bump. Consumers pin to `>=0.1,<1.0` during the 0.x phase. After 1.0, pin to `>=1.0,<2.0`.

### R5: The package grows beyond Appwrite

The most likely way this package fails long-term is scope creep: someone adds a "utility" function, then a DataFrame helper, then a VIEWS-specific schema, and it becomes pipeline-core-lite.

**Mitigation:** The "What This Package Does NOT Contain" section is a contract. Any PR that adds domain-specific logic should be rejected. The test is: "Would a non-VIEWS project using Appwrite find this useful?" If no, it doesn't belong here.

### R6: `AppwriteConfig.path_manager` removal breaks call sites

Every place that constructs `AppwriteConfig` today passes `path_manager=...`. After migration, this field is replaced with `cache_dir=...`. This is a mechanical change but it touches multiple files in multiple repos.

**Mitigation:** During Phase 1, `views-appwrite`'s `AppwriteConfig` can temporarily accept both `path_manager` (deprecated, extracts `cache_dir` from it) and `cache_dir` (preferred). Remove `path_manager` support in v0.2.0 after all consumers have migrated.

### R7: Silent staleness (inherited from C-50)

The current `AppwriteSaver` in pipeline-core catches all exceptions during upload and logs instead of raising. If `views-appwrite` changes the exception types or error codes that `DatastoreManager.upload()` raises, `AppwriteSaver`'s catch-all will still swallow them -- but the log messages may change, making debugging harder.

**Mitigation:** `DatastoreManager.upload()` should raise specific, documented exception types. `AppwriteSaver` should catch those specific types, not bare `Exception`. This is an improvement opportunity, not a blocker for Phase 1.

---

## Decision Log

Decisions made during planning and extraction. Updated as work progresses.

| # | Date | Decision | Rationale |
|---|------|----------|-----------|
| 1 | 2026-06-01 | Start from `views-faoapi`'s `appwrite.py`, not pipeline-core's `file.py` | faoapi's version has SDK 13+14 compat (`_as_dict`, `_get`), configurable timeouts, and recent bug fixes. Pipeline-core's is larger but the extra size is mostly docstrings. |
| 2 | 2026-06-01 | Use generic vocabulary (files, buckets) not domain vocabulary (predictions, forecasts) | Keeps the package reusable for non-prediction use cases and prevents domain logic from creeping in. |
| 3 | 2026-06-01 | Accept `Dict[str, Any]` for metadata, not typed dataclasses | Domain-specific metadata schemas (`PredictionMetadata`, `FileMetadata`) belong in consumer repos. The shared package should not enforce what metadata fields exist. |
| 4 | 2026-06-01 | Replace `path_manager` with `cache_dir: Optional[Path]` | Removes coupling to `ModelPathManager` (a pipeline-core concept). Consumers derive `cache_dir` from whatever path manager they use. |
| 5 | 2026-06-01 | Migrate `views-faoapi` first, then `views-pipeline-core` | faoapi is under our direct control, is in shadow deployment (low risk), and was the extraction source. Pipeline-core requires coordination with another maintainer. |
| 6 | 2026-06-01 | Keep `PredictionSaver` protocol and saver implementations in pipeline-core | These are pipeline orchestration concepts (format selection, graceful degradation policy). They happen to use Appwrite but are not about Appwrite. |
| 7 | 2026-06-01 | Broad SDK pin (`appwrite>=5.0.0`) instead of exact pin | The compat layer handles SDK differences at runtime. Consumers who need a specific version can override. **Stale — see the SDK Compatibility banner and risk register C-17 before reusing this decision.** |
| 8 | 2026-06-12 | Repository created at `views-platform/views-appwrite`; governance scaffolded (ADRs 000–010, contributor protocols, risk register) ahead of any extraction trigger. Phase 1 start is **deferred** pending in-flight work on adjacent repositories. | Records the honest current state: none of the §Datafactory triggers has clearly fired; the hold recommendation stands until upstream work settles. Resolves register C-11. |
| 9 | 2026-06-22 | Stay **parked** despite the sibling leaf `views-frames` shipping `v1.0.0` to PyPI. Adopt `views-frames` as the **scaffold template / proof-of-pattern** for this repo's eventual Phase 1, but do **not** start extraction and do **not** add `views-frames` as a dependency. | `views-frames` (numpy-only data-contract leaf, `views-platform` org) executed exactly this repo's extract→publish→shim playbook end-to-end — de-risking it and providing a copyable scaffold (hatchling+uv, `requires-python>=3.10`, MIT, single-dep + optional extras behind submodules, `type-floor` CI job, `py.typed`, in-package conformance suite, `GOVERNANCE.md` with a versioned conformance floor). But its publication is **not** one of the §Datafactory triggers, so the hold stands. The two are **sibling leaves**: neither imports the other; frame↔store integration is a *consumer* saver concern (pipeline-core/faoapi), never code in this repo. See `views-platform/views-frames/perspectives/round00/from_views-appwrite_perspective.md`. |
| 10 | 2026-07-28 | Activation of the shared client remains **deferred**, now under a **platform-ratified two-component trigger**. **Demand:** a second incident whose root cause is auth/provision handling in a duplicated client path — *whether by divergence between copies or by a defect common to them*. **Supply:** `views-pipeline-core`'s **C-221** decomposition freeing the auth/config seam. **Either component alone triggers a revisit; both together activate Phase 1.** The three repo-local triggers in §Datafactory below are **retained and remain independently sufficient**; composition is: activate on `T1 ∨ T2 ∨ T3 ∨ (demand ∧ supply)`, revisit on `demand ∨ supply`. | Ratified by **þing-01** (the cross-repo assembly on identity, secrets and configuration: `orð_dómr.md` D8 as amended by `dómr_endurmat.md`; six seats, human sign-off Simon Polichinel von der Maase). This **supersedes the unilateral character** of the hold recorded in #8/#9 — the deferral now belongs to the platform, not to this repo alone, and cannot be reversed here without returning to the þing. The demand component was deliberately widened from its original "divergence between copies" wording: þing-01 sáttmál S8 (amended) settled that the two lineages **do not diverge** on their write paths — they share the same defect — so a divergence-only trigger could not fire where the evidence actually lives. Recording it here also keeps **C-11** closed: no posture change of this repo goes unrecorded. |
| 11 | 2026-08-02 | **T1 is superseded: the trigger counts three CONSUMER APIS, not three copies of the client.** Operator ruling, recorded on views-appwrite#23: *"Once we have views-faoapi, views-crafdapi, and **views-publicapi**, we will consider the abstraction again."* Extraction is **deferred behind that named trigger**; on 2026-08-13 the count stood at **two of three** — `views-publicapi` does not exist. | #10's T1 read *"second consumer API clone… at N=3 copies"*, and on that reading it **fired** when views-crafdapi was cut on 2026-08-01, carrying its own copy of the client. The ruling counts differently and more usefully: crafdapi is the *second consumer*, so the trigger is one clone away rather than here. It is the position views-faoapi#325 already records — *"extract-to-shared, not delete… WET-before-DRY"* — stated for the clone that actually happened. Blocking an in-flight clone to design a shared package from two examples, one of which does not exist, would be **guessing the abstraction rather than observing it**. #10 is superseded on T1 only and otherwise stands; §10's habit is supersession, never erasure. |
| 12 | 2026-11-17 | **T3 FIRED. Phase 1 is ACTIVATED by operator decision, and no new þing is required.** Appwrite 1.8 renamed the Databases API to TablesDB; a key created in the console after the rename is offered only the new scope vocabulary and is refused by the old endpoints (views-crafdapi measured `401 general_unauthorized_scope` on `databases.list_documents` and success on `tablesDB.list_rows`, crafdapi project, 2026-11-13). The fix was applied in views-crafdapi (#201) and is still owed in **views-pipeline-core** (31 call sites), **views-faoapi**, **views-postprocessing** and **views-models**' `podrun`. The operator activated Phase 1 the same day. **The old plan's sequencing and cost are superseded by [Phase 1 as activated](#phase-1-as-activated-2026-11-17); its design is not.** | **T3 as written is *"a bug fix that must be applied to both copies… a cache TTL bug, a metadata race condition, or **a silent upload failure** discovered in one copy and must be fixed in both"*.** This is that, exactly, and worse than T3 imagined: five copies rather than two, and the failure mode is literally a silent upload failure, because under views-pipeline-core's ADR-047 a refused read can leave the run exiting 0. **Why no þing:** Decision #10 is þing-01-ratified and composes activation as `T1 ∨ T2 ∨ T3 ∨ (demand ∧ supply)`; #11 superseded **T1 only** and says so in its own final line. A trigger firing is the deferral's **pre-ratified exit**, so starting needs no new assembly. #10's clause that the hold *"cannot be reversed here without returning to the þing"* governs cancelling the deferral **without** a trigger, which is not what happened. What a þing could still usefully rule is the **sequencing** of five repositories migrating — an ordering question of the kind þing-02 handled for keys — and the operator declined one on 2026-11-17 in favour of starting. **The counter-argument, recorded because it is real:** T1's own ruling (#11) deliberately set the bar at three *consumer APIs* to avoid guessing an abstraction from too few examples, and `views-publicapi` still does not exist. T3 does not answer that objection; it makes it secondary. The abstraction is no longer being guessed from two examples — it is being extracted from five copies of a bug that has already been fixed once, which is observation rather than prediction. |

---


## Datafactory Notes and Recommendation

*Added 2026-06-02 after reviewing the duplication landscape and current platform priorities.*

### Assessment

The roadmap above is well-designed. The scope boundary is correct, the migration order is sensible, and the risks are honestly catalogued. The ~5,000 lines of duplicated Appwrite client code across `views-pipeline-core` and `views-faoapi` are real, and the drift between them (SDK 14 compat in faoapi only, different class names, bug fixes applied to one but not the other) will get worse over time.

That said, **the recommendation is to hold off on building this package until a concrete trigger fires.** The duplication is stable today -- it works, it's understood, and it's not blocking any current work. The cost of extraction is real (coordination with the pipeline-core maintainer, import path migration across repos, testing across both consumers), and the benefit only materialises when the duplication actively causes pain.

### Triggers that justify starting Phase 1

> **T3 FIRED 2026-11-17.** Appwrite 1.8 renamed the Databases API to TablesDB; a key issued after
> the rename cannot call the old endpoints. Found in views-crafdapi and fixed there
> (views-crafdapi#201); still owed in views-pipeline-core (31 call sites), views-faoapi,
> views-postprocessing and views-models' `podrun`. Under ADR-047 a refused read can leave the run
> exiting 0, so the failure mode is **literally T3's own named example, a silent upload failure** —
> at five copies rather than the two this trigger was written for. Decision Log **#12**.

Start this work when any of these happen:

1. **Second consumer API clone.** The moment you clone `views-faoapi` to build a World Bank or UNHCR API, you are copying the Appwrite client a third time. At N=3, extraction pays for itself immediately. This is the strongest trigger.

2. **SDK 14 upgrade in pipeline-core.** If `views-pipeline-core` needs to upgrade to Appwrite SDK 14+, the missing `_as_dict()`/`_get()` compat layer becomes a blocking problem. Rather than backporting the fix from faoapi (creating a fourth divergent copy of the compat code), extract it once into `views-appwrite`.

3. **Bug fix that must be applied to both copies.** If a cache TTL bug, a metadata race condition, or a silent upload failure is discovered in one copy and must be fixed in both, the fix-it-twice cost is the signal that shared code is overdue. — **FIRED 2026-11-17, see above.**

### Why not now

- **Only two consumers exist today**, and one (`views-postprocessing`) gets its Appwrite access transitively through `views-pipeline-core`. The actual duplication is between two repos, not N.
- **Neither copy is broken.** The SDK 14 compat gap in pipeline-core is latent (they're on SDK 13 and it works). No active bug requires a coordinated fix.
- **The datafactory migration is the current priority.** Engineering time is better spent completing the VIEWSER→datafactory transition (UNFAO historical data, remaining model migrations) than on infrastructure that isn't blocking anything.
- **The roadmap is durable.** This README serves as a ready-to-execute plan. When the trigger fires, Phase 1 can start immediately from this document without re-investigation.

### What to do instead right now

- **Keep this README as-is.** It's a good plan document. When the trigger fires, open it and start Phase 1.
- **Track the trigger conditions.** If someone proposes cloning faoapi for a new stakeholder, point them here first. If an SDK upgrade is discussed, check this document.
- **Don't let the copies drift further.** If you fix a bug in one Appwrite client, note whether the other copy has the same bug. If it does, fix both -- but don't use that as justification to extract the package immediately. Two coordinated fixes are cheaper than a premature extraction.

### Update 2026-06-22: `views-frames` 1.0.0 shipped — the sibling-leaf precedent

The platform's other root-of-the-DAG leaf, **`views-frames`** (the immutable
array+identifier data contract), is now **live on PyPI at `v1.0.0`**
(`pip install views-frames`; numpy-only, MIT, `views-platform` org). It went design →
implemented → published using *this repo's own playbook* (extract a duplicated leaf
from `views-pipeline-core`/`views-faoapi` → publish → migrate consumers behind
re-export shims). What that means here:

- **It does not change this repo's integration surface.** `views-appwrite` and
  `views-frames` are **sibling leaves**: neither imports the other. A serialized frame
  is just opaque bytes + an opaque metadata dict to the Appwrite client, so there is
  **no frame-aware code to write here**. The bridge (serialize a frame → upload bytes,
  and the inverse) lives in *consumer* savers (pipeline-core's `AppwriteSaver`, faoapi),
  not in either leaf. (Full analysis:
  `views-platform/views-frames/perspectives/round00/from_views-appwrite_perspective.md`.)
- **It is a scaffold template, not a trigger.** Publication is *not* one of the
  §Triggers above, so the hold stands (Decision Log #9). But `views-frames` 1.0.0 now
  answers every open scaffold question this repo had — copy its `pyproject.toml`,
  CI matrix + `type-floor` job, `py.typed`, in-package conformance suite, and
  `GOVERNANCE.md` (versioned conformance floor + semver-for-a-contract), swapping
  numpy→Appwrite SDK and frames→storage client. This materially lowers Phase 1 cost
  whenever a real trigger fires.
- **Watch the consumer-migration window.** As pipeline-core/faoapi open up to adopt
  `views-frames` (shims, pandas→frame), the same files that hold their duplicated
  Appwrite code are being touched. If a real trigger (a World Bank/UNHCR API clone, or
  an SDK bump) lands in that window, co-sequencing the Appwrite extraction with the
  frames adoption avoids opening those files twice — *that* is the moment to revisit
  the hold, not the frames release on its own.
- **Integration caveats to carry forward** (consumer-side, when both leaves are wired):
  the flat-columnar `io/arrow` single-blob form is the one that crosses to the store
  (`upload()` takes one file; the native npz form is multi-file); arrow writes must be
  byte-stable for content-hash dedup; and `views-frames` 1.0.0 keeps a `numpy>=1.26`
  floor whose test suite was red at `1.26.4` in review — verify before a consumer
  co-pins frames and (eventually) this client to a shared numpy.
