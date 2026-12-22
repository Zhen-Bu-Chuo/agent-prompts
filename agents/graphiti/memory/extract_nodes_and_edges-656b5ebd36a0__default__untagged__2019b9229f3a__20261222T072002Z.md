---
agent: graphiti
prompt_id: extract_nodes_and_edges-656b5ebd36a0
module: memory
variant: default
upstream_repository: getzep/graphiti
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 2019b9229f3a7a32ffe1d760da53235dc66ad4f4
source_path: graphiti_core/prompts/extract_nodes_and_edges.py
source_symbol: module._build_extract_user_prompt.1
source_lines:
- 148
- 162
source_permalink: https://github.com/getzep/graphiti/blob/2019b9229f3a7a32ffe1d760da53235dc66ad4f4/graphiti_core/prompts/extract_nodes_and_edges.py#L148-L162
source_committed_at: '2026-12-21T10:05:44Z'
release_published_at: null
fetched_at: '2026-12-22T07:20:02Z'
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
