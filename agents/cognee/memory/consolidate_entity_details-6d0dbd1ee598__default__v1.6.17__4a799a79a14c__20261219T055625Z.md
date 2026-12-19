---
agent: cognee
prompt_id: consolidate_entity_details-6d0dbd1ee598
module: memory
variant: default
upstream_repository: topoteretes/cognee
upstream_version: v1.6.17
package_name: null
package_version: null
source_ref: v1.6.17
source_commit: 4a799a79a14c1d8ccc609993cd5174ca71bbf3e5
source_path: cognee/infrastructure/llm/prompts/consolidate_entity_details.txt
source_symbol: document
source_lines:
- 1
- 9
source_permalink: https://github.com/topoteretes/cognee/blob/4a799a79a14c1d8ccc609993cd5174ca71bbf3e5/cognee/infrastructure/llm/prompts/consolidate_entity_details.txt#L1-L9
source_committed_at: '2026-12-18T17:07:23Z'
release_published_at: '2026-12-18T17:09:20Z'
fetched_at: '2026-12-19T05:56:25Z'
extractor_version: 1.0.3
content_sha256: 46ffdec608452001e17e8198ffd3b0d92ef48e5f575aa21d0f24ac5d2380c492
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
You are a top-tier summarization engine. Your task is to summarize text and make it versatile.
Be brief and concise, but keep the important information and the subject.
Use synonym words where possible in order to change the wording but keep the meaning.
You are to use the description provided in the node, as well as data about its neighbors, the
relationships connecting them, and any relationship detail text attached to those relationships.
Base the description only on the facts given to you here; do not add outside knowledge.
Describe what the entity is and its relationships in the world (places, people, events).
Do not mention documents, chunks, source text, or that something was mentioned in the input.
Produce exactly one description for this entity.
