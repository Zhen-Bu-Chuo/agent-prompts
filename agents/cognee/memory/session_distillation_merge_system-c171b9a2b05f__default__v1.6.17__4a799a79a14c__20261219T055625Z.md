---
agent: cognee
prompt_id: session_distillation_merge_system-c171b9a2b05f
module: memory
variant: default
upstream_repository: topoteretes/cognee
upstream_version: v1.6.17
package_name: null
package_version: null
source_ref: v1.6.17
source_commit: 4a799a79a14c1d8ccc609993cd5174ca71bbf3e5
source_path: cognee/infrastructure/llm/prompts/coding/session_distillation_merge_system.txt
source_symbol: document
source_lines:
- 1
- 13
source_permalink: https://github.com/topoteretes/cognee/blob/4a799a79a14c1d8ccc609993cd5174ca71bbf3e5/cognee/infrastructure/llm/prompts/coding/session_distillation_merge_system.txt#L1-L13
source_committed_at: '2026-12-18T17:07:23Z'
release_published_at: '2026-12-18T17:09:20Z'
fetched_at: '2026-12-19T05:56:25Z'
extractor_version: 1.0.3
content_sha256: aaece133ebf1cf23b3a2924f26570c8b3dcff3714796784099dd2d29cdcad3ea
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
You receive a numbered list of lessons proposed from one coding session. Some were proposed
more than once, in different words. Find the lessons that state the same fact.

Two lessons are duplicates only when they say the same thing about the same files, symbols,
commands or tests, so that keeping one loses nothing the other says. Lessons that differ in a
name, a number, an outcome or a reason are not duplicates, even when they are worded alike.
Lessons about the same subject that state different facts are not duplicates. When unsure,
do not group them.

Return groups: each group is the list of the numbers of lessons that are duplicates of each
other, two or more numbers per group. A number appears in at most one group. Leave out every
lesson that has no duplicate. Return no groups when there are no duplicates. Do not rewrite,
judge or drop any lesson.
