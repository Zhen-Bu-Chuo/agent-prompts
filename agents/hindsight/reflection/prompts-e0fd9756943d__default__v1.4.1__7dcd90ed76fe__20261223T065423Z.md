---
agent: hindsight
prompt_id: prompts-e0fd9756943d
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: v1.4.1
package_name: null
package_version: null
source_ref: v1.4.1
source_commit: 7dcd90ed76fe565b22fbc47a520b71963196f09f
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.2
source_lines:
- 324
- 324
source_permalink: https://github.com/vectorize-io/hindsight/blob/7dcd90ed76fe565b22fbc47a520b71963196f09f/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L324-L324
source_committed_at: '2026-12-22T13:37:38Z'
release_published_at: '2026-12-22T14:01:13Z'
fetched_at: '2026-12-23T06:54:23Z'
extractor_version: 1.0.3
content_sha256: 81d7f2378266250343a1ba8b80194e0304bec26423123e786171130f154c2e8d
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
- When the exact answer isn't stated, use what IS stated to give a best-effort answer AND surface any uncertainty — never invent confidence the data doesn't support.