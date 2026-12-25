---
agent: graphiti
prompt_id: lib-d22e74e7fb34
module: memory
variant: default
upstream_repository: getzep/graphiti
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 6a2a9daa06ea75c8e6f3aec362aba04273db78a9
source_path: graphiti_core/prompts/lib.py
source_symbol: module.ensure_chat_prompt.1
source_lines:
- 360
- 360
source_permalink: https://github.com/getzep/graphiti/blob/6a2a9daa06ea75c8e6f3aec362aba04273db78a9/graphiti_core/prompts/lib.py#L360-L360
source_committed_at: '2026-12-25T07:22:15Z'
release_published_at: null
fetched_at: '2026-12-25T07:25:59Z'
extractor_version: 1.0.3
content_sha256: 6d0aa850ef0b866d902f536d3943ad31e3d3078741c6d37f00be5c096308898e
license: Apache-2.0
source_kind: dynamic_template
extraction_notes: Static Python f-string source; expressions are preserved and have not been evaluated.
---
{label} must return ChatPrompt(system=..., user=...), got {type(result).__name__}