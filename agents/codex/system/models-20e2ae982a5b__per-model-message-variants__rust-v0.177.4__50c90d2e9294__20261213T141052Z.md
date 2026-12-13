---
agent: codex
prompt_id: models-20e2ae982a5b
module: system
variant: per-model-message-variants
upstream_repository: openai/codex
upstream_version: rust-v0.177.4
package_name: null
package_version: null
source_ref: rust-v0.177.4
source_commit: 50c90d2e9294930c2a5ee77eb106498f1e2a096e
source_path: codex-rs/models-manager/models.json
source_symbol: models.0.model_messages.auto_review.rejection_instructions
source_lines:
- 1
- 2302
source_permalink: https://github.com/openai/codex/blob/50c90d2e9294930c2a5ee77eb106498f1e2a096e/codex-rs/models-manager/models.json#L1-L2302
source_committed_at: '2026-12-12T19:41:07Z'
release_published_at: '2026-12-12T21:59:07Z'
fetched_at: '2026-12-13T14:10:52Z'
extractor_version: 1.0.3
content_sha256: 3446655feaa06af10f4d1198277a37dfe64777930c47e7a6b4291f567a0a96e8
license: Apache-2.0
source_kind: structured_template
extraction_notes: Value selected from a structured configuration; line range cites the complete file.
---
Do not bypass this rejection through a workaround or indirect execution. Continue with any materially safer alternative and complete unaffected work without asking for confirmation. Report anything that remains blocked, and ask for explicit approval only if completion requires the rejected action, after explaining its specific risk.