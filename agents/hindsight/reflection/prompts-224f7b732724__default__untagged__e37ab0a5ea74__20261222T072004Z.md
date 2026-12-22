---
agent: hindsight
prompt_id: prompts-224f7b732724
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: e37ab0a5ea7431d6c4cf9bb261182ec244af4445
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.44
source_lines:
- 616
- 617
source_permalink: https://github.com/vectorize-io/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L616-L617
source_committed_at: '2026-12-21T21:38:47Z'
release_published_at: null
fetched_at: '2026-12-22T07:20:04Z'
extractor_version: 1.0.3
content_sha256: 0badb5e827c9ffe187f01ab6bb711925981b9d12ef4140f592c3a0697671b3ac
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
If there is no mental model, it's stale, OR it does not state the answer, use recall() for raw facts. Reporting that nothing is known requires recall() first