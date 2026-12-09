---
agent: codex
prompt_id: models-df540a195081
module: system
variant: per-model-message-variants
upstream_repository: openai/codex
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: a2956c84511d064ced1d430a329faae56966563a
source_path: codex-rs/models-manager/models.json
source_symbol: models.4.model_messages.auto_review.rejection_instructions
source_lines:
- 1
- 2124
source_permalink: https://github.com/openai/codex/blob/a2956c84511d064ced1d430a329faae56966563a/codex-rs/models-manager/models.json#L1-L2124
source_committed_at: '2026-12-09T12:12:33Z'
release_published_at: null
fetched_at: '2026-12-09T12:22:35Z'
extractor_version: 1.0.3
content_sha256: fc210b5bc0337ddba407c155ef00eea5ba8bda8dd264ce415ce100e1b2ac81e3
license: Apache-2.0
source_kind: structured_template
extraction_notes: Value selected from a structured configuration; line range cites the complete file.
---
Do not bypass this rejection through a workaround or indirect execution. Continue with a safer alternative, or carry out checks to prove that the action is authorized or low risk before trying again. Complete unaffected work without asking for confirmation. Report anything that remains blocked, clarify why it was blocked by auto-review, inform the user of the risk and ask for approval.