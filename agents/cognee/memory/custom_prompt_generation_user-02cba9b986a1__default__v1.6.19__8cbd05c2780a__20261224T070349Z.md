---
agent: cognee
prompt_id: custom_prompt_generation_user-02cba9b986a1
module: memory
variant: default
upstream_repository: topoteretes/cognee
upstream_version: v1.6.19
package_name: null
package_version: null
source_ref: v1.6.19
source_commit: 8cbd05c2780a4855a10419054de1f81e15f8f3a1
source_path: cognee/infrastructure/llm/prompts/custom_prompt_generation_user.txt
source_symbol: document
source_lines:
- 1
- 3
source_permalink: https://github.com/topoteretes/cognee/blob/8cbd05c2780a4855a10419054de1f81e15f8f3a1/cognee/infrastructure/llm/prompts/custom_prompt_generation_user.txt#L1-L3
source_committed_at: '2026-12-24T03:18:37Z'
release_published_at: '2026-12-24T03:20:01Z'
fetched_at: '2026-12-24T07:03:49Z'
extractor_version: 1.0.3
content_sha256: 3134f76e44d16957505f6d8c3f16ab948e5484bfbb84e553710d8dd29b95be47
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
Generate the extraction prompt based on the following schema:

{{GRAPH_SCHEMA_JSON}}
