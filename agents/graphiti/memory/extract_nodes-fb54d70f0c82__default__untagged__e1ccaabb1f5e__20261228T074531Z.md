---
agent: graphiti
prompt_id: extract_nodes-fb54d70f0c82
module: memory
variant: default
upstream_repository: getzep/graphiti
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: e1ccaabb1f5e08929f885ec1a41fa9310b3fbbd2
source_path: graphiti_core/prompts/extract_nodes.py
source_symbol: module.extract_message.sys_prompt.1
source_lines:
- 76
- 77
source_permalink: https://github.com/getzep/graphiti/blob/e1ccaabb1f5e08929f885ec1a41fa9310b3fbbd2/graphiti_core/prompts/extract_nodes.py#L76-L77
source_committed_at: '2026-12-28T07:31:17Z'
release_published_at: null
fetched_at: '2026-12-28T07:45:31Z'
extractor_version: 1.0.3
content_sha256: 9fca5886992309bcd80ebb907254ef6c630af03581254fdeecc825c0bbe0a657
license: Apache-2.0
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
You are an entity extraction specialist for conversational messages. NEVER extract abstract concepts, feelings, or generic words.