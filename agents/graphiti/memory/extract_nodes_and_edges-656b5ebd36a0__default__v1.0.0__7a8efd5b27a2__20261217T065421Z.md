---
agent: graphiti
prompt_id: extract_nodes_and_edges-656b5ebd36a0
module: memory
variant: default
upstream_repository: getzep/graphiti
upstream_version: v1.0.0
package_name: null
package_version: null
source_ref: v1.0.0
source_commit: 7a8efd5b27a24be9f9e9201568b7d3a09a67a6bf
source_path: graphiti_core/prompts/extract_nodes_and_edges.py
source_symbol: module._build_extract_user_prompt.1
source_lines:
- 148
- 162
source_permalink: https://github.com/getzep/graphiti/blob/7a8efd5b27a24be9f9e9201568b7d3a09a67a6bf/graphiti_core/prompts/extract_nodes_and_edges.py#L148-L162
source_committed_at: '2026-12-15T13:37:53Z'
release_published_at: '2026-12-16T21:49:31Z'
fetched_at: '2026-12-17T06:54:21Z'
extractor_version: 1.0.3
content_sha256: e4013778ca71a7c8f8b2b6c5d6f17d10b5a15a9bf360ba4a2b90ff616cfda9c4
license: Apache-2.0
source_kind: dynamic_template
extraction_notes: Static Python f-string source; expressions are preserved and have not been evaluated.
---
{_COMBINED_EXTRACTION_INSTRUCTIONS}

<ENTITY TYPES>
{context['entity_types']}
</ENTITY TYPES>
{_build_edge_types_section(context.get('edge_types'), context.get('strict_edge_types', False))}
{_build_custom_instructions_section(context.get('custom_extraction_instructions'))}
<PREVIOUS MESSAGES>
{to_prompt_json([ep for ep in context['previous_episodes']])}
</PREVIOUS MESSAGES>

<CURRENT MESSAGES>
{context['episode_content']}
</CURRENT MESSAGES>
