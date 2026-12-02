---
agent: codex
prompt_id: history_message_interrupted-eb5052683d66
module: review
variant: default
upstream_repository: openai/codex
upstream_version: rust-v0.173.0
package_name: null
package_version: null
source_ref: rust-v0.173.0
source_commit: fcff6f6317b59220fa4a928b10c8f75cc706960d
source_path: codex-rs/core/templates/review/history_message_interrupted.md
source_symbol: document
source_lines:
- 1
- 8
source_permalink: https://github.com/openai/codex/blob/fcff6f6317b59220fa4a928b10c8f75cc706960d/codex-rs/core/templates/review/history_message_interrupted.md#L1-L8
source_committed_at: '2026-12-02T01:08:25Z'
release_published_at: '2026-12-02T02:16:28Z'
fetched_at: '2026-12-02T22:25:40Z'
extractor_version: 1.0.3
content_sha256: 034191c75f15338861ce0be2fcf28855833fc5f601b387cbc3c764032507dc86
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
<user_action>
  <context>User initiated a review task, but was interrupted. If user asks about this, tell them to re-initiate a review with `/review` and wait for it to complete.</context>
  <action>review</action>
  <results>
  None.
  </results>
</user_action>

