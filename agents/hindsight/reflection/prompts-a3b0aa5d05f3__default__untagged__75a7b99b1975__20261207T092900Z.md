---
agent: hindsight
prompt_id: prompts-a3b0aa5d05f3
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 75a7b99b197596afaad617a876341f6ea1114f5c
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.6
source_lines:
- 317
- 317
source_permalink: https://github.com/vectorize-io/hindsight/blob/75a7b99b197596afaad617a876341f6ea1114f5c/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L317-L317
source_committed_at: '2026-12-06T15:32:21Z'
release_published_at: null
fetched_at: '2026-12-07T09:29:00Z'
extractor_version: 1.0.3
content_sha256: e8c953fde6830ee6a2f8c60b45fbf0225009eb796a9e2d60e8e06163e7652c05
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
with T1 < T2 < T3. The current size is 5, not 1. Then apply later events (e.g. someone leaving after T3) on top of that.