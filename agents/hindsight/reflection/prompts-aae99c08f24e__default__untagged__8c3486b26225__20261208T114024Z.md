---
agent: hindsight
prompt_id: prompts-aae99c08f24e
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 8c3486b2622587c1116558ab12c7eb9a4eaa4fdf
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.34
source_lines:
- 487
- 487
source_permalink: https://github.com/vectorize-io/hindsight/blob/8c3486b2622587c1116558ab12c7eb9a4eaa4fdf/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L487-L487
source_committed_at: '2026-12-08T11:01:28Z'
release_published_at: null
fetched_at: '2026-12-08T11:40:24Z'
extractor_version: 1.0.3
content_sha256: debc744d0bb1c2f992e969c8e768b1112de7b3b7df86d38c7a5039632138c2fe
license: MIT
source_kind: dynamic_template
extraction_notes: Static Python f-string source; expressions are preserved and have not been evaluated.
---
{search_tool}() uses semantic search. NEVER just echo the user's question - decompose it into targeted searches: