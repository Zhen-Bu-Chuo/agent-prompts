---
agent: graphiti
prompt_id: extract_nodes-fb54d70f0c82
module: memory
variant: default
upstream_repository: getzep/graphiti
upstream_version: v1.0.1
package_name: null
package_version: null
source_ref: v1.0.1
source_commit: 946db6bd543ae45aa657bf855afd8d8a64ef1e16
source_path: graphiti_core/prompts/extract_nodes.py
source_symbol: module.extract_message.sys_prompt.1
source_lines:
- 76
- 77
source_permalink: https://github.com/getzep/graphiti/blob/946db6bd543ae45aa657bf855afd8d8a64ef1e16/graphiti_core/prompts/extract_nodes.py#L76-L77
source_committed_at: '2026-12-17T15:32:58Z'
release_published_at: '2026-12-17T15:35:50Z'
fetched_at: '2026-12-18T06:16:08Z'
extractor_version: 1.0.3
content_sha256: 9fca5886992309bcd80ebb907254ef6c630af03581254fdeecc825c0bbe0a657
license: Apache-2.0
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
You are an entity extraction specialist for conversational messages. NEVER extract abstract concepts, feelings, or generic words.