---
agent: hindsight
prompt_id: prompts-0f77fcbfec1d
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 4125649a18a3d749db569b93cd7ded802e41eb31
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.32
source_lines:
- 491
- 492
source_permalink: https://github.com/vectorize-io/hindsight/blob/4125649a18a3d749db569b93cd7ded802e41eb31/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L491-L492
source_committed_at: '2026-12-10T14:52:56Z'
release_published_at: null
fetched_at: '2026-12-10T15:04:50Z'
extractor_version: 1.0.3
content_sha256: f740f7890076d05fabf1f38d8ba723ad2f85a68cc2bb53025ae73a162f8a1f95
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
- Call `answer_ready` once you have the evidence; you are then asked for the answer. Do not write the answer before that.