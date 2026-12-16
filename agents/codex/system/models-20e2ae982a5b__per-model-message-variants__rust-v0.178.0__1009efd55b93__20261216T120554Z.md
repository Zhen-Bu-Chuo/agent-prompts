---
agent: codex
prompt_id: models-20e2ae982a5b
module: system
variant: per-model-message-variants
upstream_repository: openai/codex
upstream_version: rust-v0.178.0
package_name: null
package_version: null
source_ref: rust-v0.178.0
source_commit: 1009efd55b938f3e7c7e04d2ca19e4e54b2d389d
source_path: codex-rs/models-manager/models.json
source_symbol: models.0.model_messages.auto_review.rejection_instructions
source_lines:
- 1
- 2302
source_permalink: https://github.com/openai/codex/blob/1009efd55b938f3e7c7e04d2ca19e4e54b2d389d/codex-rs/models-manager/models.json#L1-L2302
source_committed_at: '2026-12-15T19:59:28Z'
release_published_at: '2026-12-15T22:13:51Z'
fetched_at: '2026-12-16T12:05:54Z'
extractor_version: 1.0.3
content_sha256: 3446655feaa06af10f4d1198277a37dfe64777930c47e7a6b4291f567a0a96e8
license: Apache-2.0
source_kind: structured_template
extraction_notes: Value selected from a structured configuration; line range cites the complete file.
---
Do not bypass this rejection through a workaround or indirect execution. Continue with any materially safer alternative and complete unaffected work without asking for confirmation. Report anything that remains blocked, and ask for explicit approval only if completion requires the rejected action, after explaining its specific risk.