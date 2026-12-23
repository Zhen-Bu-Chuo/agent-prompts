---
agent: hindsight
prompt_id: prompts-6a60044a6db3
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 605f5a9b51ca84a01efe8785b1323ee8170b7ba4
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.7
source_lines:
- 343
- 343
source_permalink: https://github.com/vectorize-io/hindsight/blob/605f5a9b51ca84a01efe8785b1323ee8170b7ba4/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L343-L343
source_committed_at: '2026-12-22T22:18:57Z'
release_published_at: null
fetched_at: '2026-12-23T06:54:23Z'
extractor_version: 1.0.3
content_sha256: 7e345d4995fe6e70d2238d6af8b83d9264b4819f4d158f602bbc68d6ea754034
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
For reconstructing a TIMELINE of events, order by `occurred_start` / `occurred_end` (when things happened), not `mentioned_at` (when they were retained).