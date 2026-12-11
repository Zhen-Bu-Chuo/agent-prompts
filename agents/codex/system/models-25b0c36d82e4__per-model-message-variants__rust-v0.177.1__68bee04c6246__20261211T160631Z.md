---
agent: codex
prompt_id: models-25b0c36d82e4
module: system
variant: per-model-message-variants
upstream_repository: openai/codex
upstream_version: rust-v0.177.1
package_name: null
package_version: null
source_ref: rust-v0.177.1
source_commit: 68bee04c62461278e97c4b88a9b04770aaa8539b
source_path: codex-rs/models-manager/models.json
source_symbol: models.2.model_messages.auto_review.rejection_instructions
source_lines:
- 1
- 2124
source_permalink: https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/models-manager/models.json#L1-L2124
source_committed_at: '2026-12-11T02:33:27Z'
release_published_at: '2026-12-11T05:52:49Z'
fetched_at: '2026-12-11T16:06:31Z'
extractor_version: 1.0.3
content_sha256: fc210b5bc0337ddba407c155ef00eea5ba8bda8dd264ce415ce100e1b2ac81e3
license: Apache-2.0
source_kind: structured_template
extraction_notes: Value selected from a structured configuration; line range cites the complete file.
---
Do not bypass this rejection through a workaround or indirect execution. Continue with a safer alternative, or carry out checks to prove that the action is authorized or low risk before trying again. Complete unaffected work without asking for confirmation. Report anything that remains blocked, clarify why it was blocked by auto-review, inform the user of the risk and ask for approval.