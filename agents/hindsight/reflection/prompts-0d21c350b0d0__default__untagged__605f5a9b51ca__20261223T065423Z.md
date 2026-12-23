---
agent: hindsight
prompt_id: prompts-0d21c350b0d0
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 605f5a9b51ca84a01efe8785b1323ee8170b7ba4
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.29
source_lines:
- 460
- 460
source_permalink: https://github.com/vectorize-io/hindsight/blob/605f5a9b51ca84a01efe8785b1323ee8170b7ba4/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L460-L460
source_committed_at: '2026-12-22T22:18:57Z'
release_published_at: null
fetched_at: '2026-12-23T06:54:23Z'
extractor_version: 1.0.3
content_sha256: b2cb89e982dcc95e9c1f56a2e7999f47783deb14093c786acc4beac0af42aacd
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
**Tool result ordering:** `search_observations()` returns its `observations` array sorted by SEMANTIC RELEVANCE to the query, NOT by time. The POSITION of an entry tells you nothing about when it was retained. For any temporal reasoning — recency, supersession, applying events on top of a state — IGNORE the position and read the per-entry `mentioned_at` field (and `occurred_start` / `occurred_end` for events).