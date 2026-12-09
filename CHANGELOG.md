[1.4.6]

- Base image cloudron/base 6.0.2 (Ubuntu security updates).
- Upstream Meilisearch 1.59.0 to 1.60.0.
- Security: API keys are redacted so they no longer appear in the logs (PR #6771; upstream reports that a key
  allowed only to read `/metrics` could see the `remoteExport` API key there). Renaming an index now checks that
  the caller may use the new uid (PR #6758).
- **The store is upgraded in place on the first start**, as for every minor release: the version file moves from
  1.59.0 to 1.60.0 through the supervised `upgradeDatabase` task. The notes list no data migration, and upstream
  adds no new upgrade step in this release. To go back, restore the backup taken before the update: 1.59.0
  cannot open an upgraded store, so the package rebuilds it from the snapshot or dump in that backup, and
  anything written after the backup is lost. The dump format is unchanged.
- The experimental `ignoreEmbedderFailure` setting can now be switched at runtime and overrides
  `MEILI_EXPERIMENTAL_CONFIG_EMBEDDER_FAILURE_MODES` when true (PR #6764). The `/render-template` route and the
  `_vectors ... EXISTS` filters no longer need an experimental feature (PR #6775). The experimental feature
  `disableDocumentsFetchQueue` is removed; document routes always use the search queue.
- Fix: changing `typoTolerance.disableOnNumbers` reindexes correctly (PR #6773).

[1.4.5]

- Upstream Meilisearch 1.58.0 to 1.59.0. No security fixes are listed in the release notes.
- **The store is upgraded in place on the first start.** This version changes how each index stores the state of
  its embedders. To go back, restore the backup taken before the update: 1.58.0 cannot open an upgraded store, so
  the package rebuilds it from the snapshot or dump in that backup, and anything written after the backup is lost.
  The dump format is unchanged.
- `totalHits`, `totalPages` and `estimatedTotalHits` respect `pagination.maxTotalHits` again (PR #6496). Recent
  versions reported the full count, so a search matching more documents than the limit (1,000 unless you changed
  it) now reports the limit.
- Two new filters for the experimental `multimodal` feature list the documents whose template failed to render or
  which failed to embed: `_vectors.<embedder>.renderingError EXISTS` and `_vectors.<embedder>.embeddingError EXISTS`
  (PR #6701). Failures from before this update are not listed.
- The performance details of a federated search report the time spent applying `distinct` (PR #6751).

[1.4.4]

- Upstream Meilisearch 1.56.2 to 1.58.0 (includes 1.57.0). No security fixes are listed in the release notes.
- Search results can differ after this update: a federated search no longer skips every other ranking rule
  where relevancy and sort rules are interleaved, a regression since 1.54 (PR #6731), and typo tolerance now
  treats a concatenated match such as `spiderman` for the query `spider man` as equal to a one-typo match
  (PR #6740).
- New index setting `wordPosition.enabled` (default `true`). Setting it to `false` speeds up indexing, at the
  cost of the `wordPosition` ranking rule and part of `attribute` and `exactness` (PR #6708). Changing it
  reindexes the searchable fields.
- New route and body parameter to read the target state of dynamic search rules (PR #6715), which needs
  Enterprise Edition.
- Upstream's licence expression now also names the OpenLDAP licence for the LMDB connector (PR #6732). The
  release notes state no dump or snapshot format change and no migration; the store is upgraded in place on
  the first start, as on every version change.

[1.4.3]

- Upstream Meilisearch 1.56.0 to 1.56.2 (includes 1.56.1). Security fixes in 1.56.1, which upstream says make
  updating recommended for all users: memory consumption and runtime of long filters (PR #6695) and rustls
  0.23.45 to 0.23.46 (PR #6706). Also fixes ranking scores greater than 1 (PR #6703), a panic when changing
  searchable attributes after a document update inserted new nested fields (PR #6700), snapshot creation
  failing when the map size was not a multiple of the page size (PR #6699), and, in 1.56.2, a leftover debug
  statement that could impede performance (PR #6725). The upstream Docker image the package takes `meilitool`
  from also refreshes its CA certificates (PR #6705). No dump or snapshot format change is stated in the
  release notes.

[1.4.2]

- Upstream Meilisearch 1.55.0 to 1.56.0. New `sampledCount` option for the facet distribution (a rough
  estimate that is quicker than sorting by `count`), embedder indexing now gives up early when the embedder
  cannot take the load or is unavailable for too long and honours `Retry-After` in seconds, general search
  performance work (PR #6571), and a fix for a wrong binary quantization state after deleting embedders
  (PR #6679). Dependency updates include heed (PR #6687) and rustls 0.23.43 to 0.23.45 (PR #6672). No
  dump or snapshot format change is stated in the release notes.

[1.4.1]

- Base image cloudron/base 6.0.0 to 6.0.1: Ubuntu security updates, including the removal of the
  compromised eMudhra emSign ECC Root CA - G3 from the trusted certificates.

[1.4.0]

- Base image cloudron/base 5.1.0 to 6.0.0 (Ubuntu 26.04, glibc 2.43). Meilisearch is a single
  binary and the package installs nothing with apt, so the move needs no runtime change.
- Upstream Meilisearch 1.54.0 to 1.55.0. New optional `inlineRule` search parameter to preview a
  dynamic search rule (needs Enterprise Edition and the `dynamicSearchRules` experimental feature),
  and a facet distribution entry in `showPerformanceDetails`. Also fixes a search-time panic when
  highlighting some documents, and includes 1.54.1 to 1.54.3 (embedder and geo fixes, dynamic search
  rule task fixes, and an upstream stability fix). Two fixes change relevancy or embedding behaviour
  in edge cases, as upstream's compatibility policy allows. No dump or snapshot format change is
  stated in the release notes.

[1.3.0]

- Tenant tokens, for apps that give each of their users a search limited to their own documents.
  Set `MEILISEARCH_TENANT_TOKEN_KEY=true` in `/app/data/env` and restart: the app creates a
  search-only signing key and writes it to `/app/data/tenant-token-signing-key.env`. Setting it back
  to `false` deletes the key and revokes every token it signed. `meili-token.sh` in the Terminal signs,
  decodes and tests tokens, and manages per-app signing keys. See `docs/TENANT-TOKENS.md`.
- A backup now records which dump it completed, in `/app/data/dumps/latest`, and a rebuild imports
  that dump rather than whichever is newest, so a half-written dump is never used. Backups made
  before 1.3.0 have no pointer and fall back to the newest dump, as before.
- The tooling and the dump pointer are james's, ported from his package with thanks.

[1.2.0]

- Restoring a backup now rolls the search data back too. Before this release, an in-place restore
  returned `/app/data` to the backup but left the live search store as it was, because the store
  lives in a persistent directory the platform does not touch on restore. The package now declares
  a `restoreCommand`: after a restore, the live store is moved aside to `/app/db/quarantine-<time>`
  (kept for 30 days) and rebuilt from the backup's snapshot. If a backup carries no snapshot, the
  live store is kept and a warning is logged, rather than being replaced by nothing.
- Each backup now also takes a Meilisearch dump beside the snapshot. The dump is the
  version-portable artefact, and it gives the upgrade-failure fallback something to rebuild from.
  Set `MEILISEARCH_BACKUP_DUMP=false` in `/app/data/env` to skip it on a very large store.
- A failed backup is now visible. It writes `/app/data/BACKUP-FAILED.txt`, which the app prints in
  its log at every start until a later backup succeeds. The backup command still reports success
  to the platform, because on Cloudron a failing backup command stops the backup of every other app
  on the server.
- Thanks to james for the review that found all three.

[1.1.0]

- Upstream Meilisearch 1.53.2 to 1.54.0. Breaking API change to dynamic search rules `actions` field (list restructured to object with `pin` and `scale` sub-fields); existing rules are migrated automatically during upgrade. New DSR scale action for boosting, deboosting or hiding documents. New `/mcp` endpoint for Model Context Protocol (requires `mcpRoute` experimental feature). Auth crate internal dependency bump; no operator action required. Two new experimental settings: `MEILI_EXPERIMENTAL_DSR_FUEL_MAX_SCALE_ACTIONS` and `MEILI_EXPERIMENTAL_DSR_FUEL_SCALE_FUEL`.
- Base image cloudron/base 5.0.0 to 5.1.0: the Ubuntu 24.04.4 point release, with its OS security
  updates. Same Ubuntu 24.04 release and glibc 2.39.

[1.0.3]

- Meilisearch 1.53.2 (from 1.53.1). Bug fixes: removal of 100ms task replication penalty, stop-words no longer highlighted in search results, and last indexed documents included in exactness ranking when updating searchable attributes. Security hardening: authorization tied to index opening. Updated charabia dependency to 0.10.0. No operator action required.

[1.0.2]

- Meilisearch 1.53.1 (from 1.52.0). Upstream's 1.53.0 security section covers its own GitHub Actions workflows and a quinn-proto dependency bump, neither of which is a fix a Meilisearch operator is exposed to
- New upstream: foreign-filter sharding with the retrieval limit raised from 100 to 1000 documents, and `indexSize`/`usedIndexSize` added to the stats endpoints
- New opt-in environment variable `MEILI_EXPERIMENTAL_TASK_QUEUE_MAX_READERS` caps simultaneous LMDB read transactions on the task queue

# Changelog

[1.0.1]

- Upstream Meilisearch 1.51.0 to 1.52.0 (38 commits). New experimental tasks/batches streaming
  routes (`GET /tasks/stream`, `GET /batches/stream`), off by default and enabled only via
  `MEILI_EXPERIMENTAL_ENABLE_TASKS_STREAMING_ROUTE`; no existing flag this package passes was
  renamed or removed.
- First release in which this package performs its supervised in-place database upgrade over an
  existing store: on first boot after the update, Meilisearch runs an `upgradeDatabase` task under
  the package's supervised-upgrade machinery (version marker, resumable, stop-safe) before serving.
  Expect a longer first boot on populated instances.

[1.0.0]

- Initial release. Packages Meilisearch 1.51.0 on cloudron/base:5.0.0, with the upstream release
  binary and meilitool pinned by sha256 and left unmodified.
- Headless search API in production mode: no dashboard, no single sign-on, no proxy authentication.
  GET /health is the one route that stays open, which is what Cloudron's health check uses; every
  other route requires the master key or a key minted from it.
- The master key is generated once on first start, stored at /app/data/master-key, and never
  regenerated, because every key Meilisearch issues afterwards is derived from it.
- Database-class backup design: the Meilisearch data store lives on a persistentDirs path
  (/app/db), out of the ordinary backup file walk, while a backupCommand asks the live instance
  over its own API for a consistent snapshot into /app/data. Backup while idle, backup under heavy
  indexing churn, in-place restore, clone, rollback restore, and dump import are all exercised.
- The entrypoint distinguishes a fresh install, a clone, an in-place restore, a rollback restore
  and a version-mismatched store, and imports the newest snapshot or dump, or runs a supervised
  --upgrade-db migration, as appropriate.
- MEILI_MAX_INDEXING_MEMORY is computed from the cgroup limit on every boot, because Meilisearch
  otherwise sizes its indexing buffers from host-visible RAM rather than the container limit.
- memoryLimit is 4 GB, set from a measured anonymous-memory peak while indexing one million
  documents, not from a guess.
- Analytics are disabled unconditionally. Operator overrides live in /app/data/env.
