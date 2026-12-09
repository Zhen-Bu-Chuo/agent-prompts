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
source_commit: e88c9942f3d1b8940f9cdf2b79399bc25ba7a6d6
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.34
source_lines:
- 503
- 503
source_permalink: https://github.com/vectorize-io/hindsight/blob/e88c9942f3d1b8940f9cdf2b79399bc25ba7a6d6/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L503-L503
source_committed_at: '2026-12-09T11:36:30Z'
release_published_at: null
fetched_at: '2026-12-09T12:22:43Z'
extractor_version: 1.0.3
content_sha256: debc744d0bb1c2f992e969c8e768b1112de7b3b7df86d38c7a5039632138c2fe
license: MIT
source_kind: dynamic_template
extraction_notes: Static Python f-string source; expressions are preserved and have not been evaluated.
---
{search_tool}() uses semantic search. NEVER just echo the user's question - decompose it into targeted searches: