---
agent: hindsight
prompt_id: prompts-3aee150c5eb7
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: v1.3.3
package_name: null
package_version: null
source_ref: v1.3.3
source_commit: b4d4232574d8c9065118b011e4aab92bb3ea6131
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.10
source_lines:
- 351
- 351
source_permalink: https://github.com/vectorize-io/hindsight/blob/b4d4232574d8c9065118b011e4aab92bb3ea6131/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L351-L351
source_committed_at: '2026-12-18T14:32:13Z'
release_published_at: '2026-12-18T15:01:27Z'
fetched_at: '2026-12-19T05:56:35Z'
extractor_version: 1.0.3
content_sha256: 50285d80671bde6eda1c73b2e529561b9571c9d1beea2fb021205aac757e0573
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
When the data is genuinely ambiguous: SAY SO in your answer. Name the conflicting facts. Explain why they can't be reconciled. Give a range or a best-effort interpretation with explicit uncertainty (e.g. 'between X and Y, depending on [unresolved condition]'; or 'the most recent statement says A, but B was stated earlier and the gap isn't accounted for in any later fact').