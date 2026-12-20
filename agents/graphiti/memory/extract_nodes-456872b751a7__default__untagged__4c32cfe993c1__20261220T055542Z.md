---
agent: graphiti
prompt_id: extract_nodes-456872b751a7
module: memory
variant: default
upstream_repository: getzep/graphiti
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 4c32cfe993c1d9ef8f07ffa283b00cb65cec7985
source_path: graphiti_core/prompts/extract_nodes.py
source_symbol: module.extract_json.sys_prompt.1
source_lines:
- 206
- 207
source_permalink: https://github.com/getzep/graphiti/blob/4c32cfe993c1d9ef8f07ffa283b00cb65cec7985/graphiti_core/prompts/extract_nodes.py#L206-L207
source_committed_at: '2026-12-19T19:32:16Z'
release_published_at: null
fetched_at: '2026-12-20T05:55:42Z'
extractor_version: 1.0.3
content_sha256: a7b4765e61d25b2c32ec503fb7f25212f90aec0e31e56d6e52addc60f37cceda
license: Apache-2.0
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
You are an entity extraction specialist for JSON data. NEVER extract abstract concepts, dates, or generic field values.