---
agent: codex
prompt_id: models-1e6856a2abac
module: system
variant: per-model-message-variants
upstream_repository: openai/codex
upstream_version: rust-v0.180.0
package_name: null
package_version: null
source_ref: rust-v0.180.0
source_commit: cc8ab2ea5654c15673ca3095fee461c88429a0c3
source_path: codex-rs/models-manager/models.json
source_symbol: models.11.model_messages.token_budget.reminder_message_template
source_lines:
- 1
- 2302
source_permalink: https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/models-manager/models.json#L1-L2302
source_committed_at: '2026-12-23T00:05:39Z'
release_published_at: '2026-12-23T01:47:07Z'
fetched_at: '2026-12-23T06:54:10Z'
extractor_version: 1.0.3
content_sha256: 840af84260ef8d951f5fc7e4cef7e3bb61b2b063621b117f0a2604aba9a60bf1
license: Apache-2.0
source_kind: structured_template
extraction_notes: Value selected from a structured configuration; line range cites the complete file.
---
<context_window_reminder>
Your current context window is nearly exhausted; only {n_remaining} tokens remain. Before starting a new context window, save concise progress notes with the `notes` tool with the goal, decisions, progress, learnings, next steps, and the window ID and item ID of every relevant user request still being solved, as well as important actions/tool calls for future reference. Note that every non-assistant item, such as user, developer, tool response, has an item id `[id: ...]` that is immediately after its item content. You should write or append notes in a way to best help you recover in a new context window. It is also a good idea to clean up your old notes if they become obsolete or irrelevant. Future context windows will not automatically include the current conversation. After saving your state, call `functions.new_context` to continue in a fresh context window.
</context_window_reminder>