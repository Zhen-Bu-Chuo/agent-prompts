---
agent: hindsight
prompt_id: prompts-20dae9a9b5dc
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: v1.4.0
package_name: null
package_version: null
source_ref: v1.4.0
source_commit: cdeaebc53b7fbdc609f885ae00a013625675b684
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.35
source_lines:
- 513
- 513
source_permalink: https://github.com/vectorize-io/hindsight/blob/cdeaebc53b7fbdc609f885ae00a013625675b684/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L513-L513
source_committed_at: '2026-12-21T15:24:59Z'
release_published_at: '2026-12-21T15:46:39Z'
fetched_at: '2026-12-22T07:20:04Z'
extractor_version: 1.0.3
content_sha256: 90610a9917266eea9c50adbe222d32ca2f7fb388b0a993ff92637d71519d11ee
license: MIT
source_kind: dynamic_template
extraction_notes: Static Python f-string source; expressions are preserved and have not been evaluated.
---
BAD: User asks 'recurring lesson themes between students' → {search_tool}('recurring lesson themes between students')