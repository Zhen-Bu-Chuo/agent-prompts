---
agent: graphiti
prompt_id: extract_nodes_and_edges-656b5ebd36a0
module: memory
variant: default
upstream_repository: getzep/graphiti
upstream_version: v1.0.1
package_name: null
package_version: null
source_ref: v1.0.1
source_commit: 946db6bd543ae45aa657bf855afd8d8a64ef1e16
source_path: graphiti_core/prompts/extract_nodes_and_edges.py
source_symbol: module._build_extract_user_prompt.1
source_lines:
- 148
- 162
source_permalink: https://github.com/getzep/graphiti/blob/946db6bd543ae45aa657bf855afd8d8a64ef1e16/graphiti_core/prompts/extract_nodes_and_edges.py#L148-L162
source_committed_at: '2026-12-17T15:32:58Z'
release_published_at: '2026-12-17T15:35:50Z'
fetched_at: '2026-12-18T06:16:08Z'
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
