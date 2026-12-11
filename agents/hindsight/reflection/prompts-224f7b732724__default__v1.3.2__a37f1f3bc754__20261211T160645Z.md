---
agent: hindsight
prompt_id: prompts-224f7b732724
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: v1.3.2
package_name: null
package_version: null
source_ref: v1.3.2
source_commit: a37f1f3bc7541195ffbb1492b34d957198475698
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.44
source_lines:
- 616
- 617
source_permalink: https://github.com/vectorize-io/hindsight/blob/a37f1f3bc7541195ffbb1492b34d957198475698/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L616-L617
source_committed_at: '2026-12-10T16:58:01Z'
release_published_at: '2026-12-10T17:25:53Z'
fetched_at: '2026-12-11T16:06:45Z'
extractor_version: 1.0.3
content_sha256: 0badb5e827c9ffe187f01ab6bb711925981b9d12ef4140f592c3a0697671b3ac
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
If there is no mental model, it's stale, OR it does not state the answer, use recall() for raw facts. Reporting that nothing is known requires recall() first