---
agent: hindsight
prompt_id: prompts-e0fd9756943d
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: c48e03cb5a40892b520a85688cea0569a357c4c8
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.2
source_lines:
- 337
- 337
source_permalink: https://github.com/vectorize-io/hindsight/blob/c48e03cb5a40892b520a85688cea0569a357c4c8/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L337-L337
source_committed_at: '2026-12-16T16:43:22Z'
release_published_at: null
fetched_at: '2026-12-17T06:54:24Z'
extractor_version: 1.0.3
content_sha256: 81d7f2378266250343a1ba8b80194e0304bec26423123e786171130f154c2e8d
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
- When the exact answer isn't stated, use what IS stated to give a best-effort answer AND surface any uncertainty — never invent confidence the data doesn't support.