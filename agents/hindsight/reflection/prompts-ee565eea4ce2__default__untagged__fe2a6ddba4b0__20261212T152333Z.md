---
agent: hindsight
prompt_id: prompts-ee565eea4ce2
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: fe2a6ddba4b05af7a0acced50cc207bcc97ec001
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.27
source_lines:
- 438
- 440
source_permalink: https://github.com/vectorize-io/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L438-L440
source_committed_at: '2026-12-11T17:20:06Z'
release_published_at: null
fetched_at: '2026-12-12T15:23:33Z'
extractor_version: 1.0.3
content_sha256: 24e7d176db7dc39cb6231dfad065cecd8dd7ab93320ad600b1777fbe6946267e
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
- MANDATORY: If search_observations returns 0 results, OR returns observations that do not STATE the answer, you MUST call recall() before giving up. Never report that the bank holds nothing about something until recall() has run with the question's key terms verbatim