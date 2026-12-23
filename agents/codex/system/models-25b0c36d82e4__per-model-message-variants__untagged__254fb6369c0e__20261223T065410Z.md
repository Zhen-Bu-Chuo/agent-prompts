---
agent: codex
prompt_id: models-25b0c36d82e4
module: system
variant: per-model-message-variants
upstream_repository: openai/codex
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 254fb6369c0ee81c68cdcf0c996116e7156410a4
source_path: codex-rs/models-manager/models.json
source_symbol: models.2.model_messages.auto_review.rejection_instructions
source_lines:
- 1
- 2302
source_permalink: https://github.com/openai/codex/blob/254fb6369c0ee81c68cdcf0c996116e7156410a4/codex-rs/models-manager/models.json#L1-L2302
source_committed_at: '2026-12-23T04:07:13Z'
release_published_at: null
fetched_at: '2026-12-23T06:54:10Z'
extractor_version: 1.0.3
content_sha256: 3446655feaa06af10f4d1198277a37dfe64777930c47e7a6b4291f567a0a96e8
license: Apache-2.0
source_kind: structured_template
extraction_notes: Value selected from a structured configuration; line range cites the complete file.
---
Do not bypass this rejection through a workaround or indirect execution. Continue with any materially safer alternative and complete unaffected work without asking for confirmation. Report anything that remains blocked, and ask for explicit approval only if completion requires the rejected action, after explaining its specific risk.