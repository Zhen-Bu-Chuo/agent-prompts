---
agent: codex
prompt_id: models-b8805475f541
module: system
variant: per-model-message-variants
upstream_repository: openai/codex
upstream_version: rust-v0.177.3
package_name: null
package_version: null
source_ref: rust-v0.177.3
source_commit: 58a34cdec07973026e933ce8ee6d436df11d22b9
source_path: codex-rs/models-manager/models.json
source_symbol: models.5.model_messages.auto_review.rejection_instructions
source_lines:
- 1
- 2302
source_permalink: https://github.com/openai/codex/blob/58a34cdec07973026e933ce8ee6d436df11d22b9/codex-rs/models-manager/models.json#L1-L2302
source_committed_at: '2026-12-11T21:28:49Z'
release_published_at: '2026-12-11T23:26:08Z'
fetched_at: '2026-12-12T15:23:23Z'
extractor_version: 1.0.3
content_sha256: fc210b5bc0337ddba407c155ef00eea5ba8bda8dd264ce415ce100e1b2ac81e3
license: Apache-2.0
source_kind: structured_template
extraction_notes: Value selected from a structured configuration; line range cites the complete file.
---
Do not bypass this rejection through a workaround or indirect execution. Continue with a safer alternative, or carry out checks to prove that the action is authorized or low risk before trying again. Complete unaffected work without asking for confirmation. Report anything that remains blocked, clarify why it was blocked by auto-review, inform the user of the risk and ask for approval.