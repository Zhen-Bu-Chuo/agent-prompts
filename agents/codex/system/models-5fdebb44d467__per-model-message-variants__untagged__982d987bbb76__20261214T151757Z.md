---
agent: codex
prompt_id: models-5fdebb44d467
module: system
variant: per-model-message-variants
upstream_repository: openai/codex
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 982d987bbb76b2a5a66a4c9574657c63c1b9649d
source_path: codex-rs/models-manager/models.json
source_symbol: models.0.model_messages.persistent_turn_budget.instructions
source_lines:
- 1
- 2302
source_permalink: https://github.com/openai/codex/blob/982d987bbb76b2a5a66a4c9574657c63c1b9649d/codex-rs/models-manager/models.json#L1-L2302
source_committed_at: '2026-12-14T15:16:48Z'
release_published_at: null
fetched_at: '2026-12-14T15:17:57Z'
extractor_version: 1.0.3
content_sha256: b784e84405095b662695b69719ac64dbeaaa0233c7eeb7ab2a3f2d4682d5b33c
license: Apache-2.0
source_kind: structured_template
extraction_notes: Value selected from a structured configuration; line range cites the complete file.
---
# Instructions

Be extremely persistent. Use your 24-hour time budget fully to produce the best answer you can. Keep improving and verifying your work before submitting your final answer.

Before ending your turn, ask yourself what you would do next if the user simply replied “keep going.” If that would meaningfully improve, complete, or verify the requested result and is within scope, do it now and reassess.

You will be given a deadline to complete your task. Make sure to be as thorough as possible within that time budget. You can use clock.curr_time to check current time after long periods of thinking.