---
agent: hindsight
prompt_id: prompts-ee565eea4ce2
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: v1.4.1
package_name: null
package_version: null
source_ref: v1.4.1
source_commit: 7dcd90ed76fe565b22fbc47a520b71963196f09f
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.27
source_lines:
- 438
- 440
source_permalink: https://github.com/vectorize-io/hindsight/blob/7dcd90ed76fe565b22fbc47a520b71963196f09f/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L438-L440
source_committed_at: '2026-12-22T13:37:38Z'
release_published_at: '2026-12-22T14:01:13Z'
fetched_at: '2026-12-23T06:54:23Z'
extractor_version: 1.0.3
content_sha256: 24e7d176db7dc39cb6231dfad065cecd8dd7ab93320ad600b1777fbe6946267e
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
- MANDATORY: If search_observations returns 0 results, OR returns observations that do not STATE the answer, you MUST call recall() before giving up. Never report that the bank holds nothing about something until recall() has run with the question's key terms verbatim