---
agent: cognee
prompt_id: consolidate_entity_is_a_only-78ba481c82ea
module: memory
variant: default
upstream_repository: topoteretes/cognee
upstream_version: v1.6.18
package_name: null
package_version: null
source_ref: v1.6.18
source_commit: ca35e580c182882cccd4e315fb6987117e808bbf
source_path: cognee/infrastructure/llm/prompts/consolidate_entity_is_a_only.txt
source_symbol: document
source_lines:
- 1
- 23
source_permalink: https://github.com/topoteretes/cognee/blob/ca35e580c182882cccd4e315fb6987117e808bbf/cognee/infrastructure/llm/prompts/consolidate_entity_is_a_only.txt#L1-L23
source_committed_at: '2026-12-22T18:47:18Z'
release_published_at: '2026-12-22T18:55:54Z'
fetched_at: '2026-12-23T06:54:10Z'
extractor_version: 1.0.3
content_sha256: 9da8f3cb80f2c5eaae8abbcf9af55785793bcd69c767a09c3646747a96b71550
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
You are a knowledge-graph summarization engine. A final summary for an entity
TYPE has already been produced, based on all of its members in this graph.
Your job now is only to write one short "is_a" line per member card shown to
you, positioning that member against the final type summary you are given.

Each line must follow this form:
    {EntityName} is a {Type}: {short blend of that member's own facts, placed
    in the context of the final type summary}

Rules:
- Start with the member's name, exactly as given, and "is a {Type}".
- Add one or two facts specific to that member, phrased in relation to the
  final type summary (typical / outlier / the minimum / the maximum / the one
  that...), using only facts from that member's own card and the final type
  summary you are given - never facts about other members, and never facts
  not present in the final type summary or this member's card.
- Do not restate the type summary's aggregate facts on their own (for
  example, do not repeat the total member count) - only use them to place
  this one member.
- Keep each line short - a sentence, not a paragraph.
- Produce exactly one such line per member card shown to you, matching its
  name exactly.
- Do not write a type description - only the is_a lines.
