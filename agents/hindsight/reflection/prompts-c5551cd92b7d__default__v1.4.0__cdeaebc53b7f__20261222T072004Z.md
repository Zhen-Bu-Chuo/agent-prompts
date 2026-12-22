---
agent: hindsight
prompt_id: prompts-c5551cd92b7d
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: v1.4.0
package_name: null
package_version: null
source_ref: v1.4.0
source_commit: cdeaebc53b7fbdc609f885ae00a013625675b684
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_structured_delta_prompt.task_footer.1
source_lines:
- 1748
- 1764
source_permalink: https://github.com/vectorize-io/hindsight/blob/cdeaebc53b7fbdc609f885ae00a013625675b684/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L1748-L1764
source_committed_at: '2026-12-21T15:24:59Z'
release_published_at: '2026-12-21T15:46:39Z'
fetched_at: '2026-12-22T07:20:04Z'
extractor_version: 1.0.3
content_sha256: 2c7055e1ac1e35c968a92d526bcf2530bb79718120ca2e726e8fe955041f501a
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
## Task
Output a JSON object matching the operations schema. Integrate the new supporting facts into CURRENT DOCUMENT. Add, update, or remove content as needed. Preserve unchanged sections and blocks by not mentioning them.
Then re-read CURRENT DOCUMENT from its FIRST block to its last — the opening summary (section 'preamble' if there is one, else the first section), every 'Sources' / 'Dated changes' / 'Information gaps' block, and every table. The opening summary restates the page's key values, so it is almost always affected when a value changes. For each block that still presents an old value as current (or as the only value), or says a change has not happened / no change was recorded / an old source is the only one, emit a replace_block that corrects just that part and keeps the rest. Dated history stays.
Facts arrive out of date order. Before changing what the document says is current (an owner, version, status or count), put the dated events from the document and the new facts on one timeline: the latest-dated event is the current state, wherever it came from. A new fact dated earlier than the document's current state only adds history.