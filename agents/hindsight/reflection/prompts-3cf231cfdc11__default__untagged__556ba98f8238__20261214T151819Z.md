---
agent: hindsight
prompt_id: prompts-3cf231cfdc11
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 556ba98f82383e9a3c1eb8f8862611d69f86a01a
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_agent_user_prompt.1
source_lines:
- 191
- 191
source_permalink: https://github.com/vectorize-io/hindsight/blob/556ba98f82383e9a3c1eb8f8862611d69f86a01a/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L191-L191
source_committed_at: '2026-12-14T15:12:29Z'
release_published_at: null
fetched_at: '2026-12-14T15:18:19Z'
extractor_version: 1.0.3
content_sha256: 4203e12e801155e35068c63e79e2fe47089016e66c95df92f1f31c5dd649de11
license: MIT
source_kind: dynamic_template
extraction_notes: Static Python f-string source; expressions are preserved and have not been evaluated.
---
{_current_datetime_section(tz)}\n\n{query}{mission_section}{output_language_directive(llm_output_language)}