# OpenAI Codex prompt and mechanism sources

- Repository: [`openai/codex`](https://github.com/openai/codex)
- Selected release/branch: `rust-v0.177.1`
- Commit: `68bee04c62461278e97c4b88a9b04770aaa8539b`
- SPDX metadata: `Apache-2.0`
- Collection status: `partial`

## Selected source files

| Module | Extractor | Pinned source |
| --- | --- | --- |
| `modes` | `raw` | [`codex-rs/collaboration-mode-templates/templates/default.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/collaboration-mode-templates/templates/default.md) |
| `modes` | `raw` | [`codex-rs/collaboration-mode-templates/templates/plan.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/collaboration-mode-templates/templates/plan.md) |
| `system` | `raw` | [`codex-rs/core/gpt-5.1-codex-max_prompt.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/core/gpt-5.1-codex-max_prompt.md) |
| `system` | `raw` | [`codex-rs/core/gpt-5.2-codex_prompt.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/core/gpt-5.2-codex_prompt.md) |
| `system` | `raw` | [`codex-rs/core/gpt_5_1_prompt.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/core/gpt_5_1_prompt.md) |
| `system` | `raw` | [`codex-rs/core/gpt_5_2_prompt.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/core/gpt_5_2_prompt.md) |
| `system` | `raw` | [`codex-rs/core/gpt_5_codex_prompt.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/core/gpt_5_codex_prompt.md) |
| `subagents` | `raw` | [`codex-rs/core/templates/agents/orchestrator.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/core/templates/agents/orchestrator.md) |
| `subagents`, `system` | `raw` | [`codex-rs/core/templates/collab/experimental_prompt.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/core/templates/collab/experimental_prompt.md) |
| `review` | `raw` | [`codex-rs/core/templates/review/history_message_completed.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/core/templates/review/history_message_completed.md) |
| `review` | `raw` | [`codex-rs/core/templates/review/history_message_interrupted.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/core/templates/review/history_message_interrupted.md) |
| `tools` | `raw` | [`codex-rs/core/templates/search_tool/request_plugin_install_description.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/core/templates/search_tool/request_plugin_install_description.md) |
| `tools` | `raw` | [`codex-rs/core/templates/search_tool/tool_description.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/core/templates/search_tool/tool_description.md) |
| `planning` | `raw` | [`codex-rs/ext/goal/templates/goals/budget_limit.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/ext/goal/templates/goals/budget_limit.md) |
| `planning` | `raw` | [`codex-rs/ext/goal/templates/goals/continuation.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/ext/goal/templates/goals/continuation.md) |
| `planning` | `raw` | [`codex-rs/ext/goal/templates/goals/objective_updated.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/ext/goal/templates/goals/objective_updated.md) |
| `memory` | `raw` | [`codex-rs/ext/memories/templates/memories/read_path.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/ext/memories/templates/memories/read_path.md) |
| `memory` | `raw` | [`codex-rs/ext/memories/templates/memories/read_path_v2.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/ext/memories/templates/memories/read_path_v2.md) |
| `skills` | `raw` | [`codex-rs/memories/write/templates/extensions/ad_hoc/instructions.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/memories/write/templates/extensions/ad_hoc/instructions.md) |
| `memory` | `raw` | [`codex-rs/memories/write/templates/memories/consolidation.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/memories/write/templates/memories/consolidation.md) |
| `memory` | `raw` | [`codex-rs/memories/write/templates/memories/consolidation_v2.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/memories/write/templates/memories/consolidation_v2.md) |
| `memory` | `raw` | [`codex-rs/memories/write/templates/memories/stage_one_input.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/memories/write/templates/memories/stage_one_input.md) |
| `memory` | `raw` | [`codex-rs/memories/write/templates/memories/stage_one_input_v2.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/memories/write/templates/memories/stage_one_input_v2.md) |
| `memory` | `raw` | [`codex-rs/memories/write/templates/memories/stage_one_system.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/memories/write/templates/memories/stage_one_system.md) |
| `memory` | `raw` | [`codex-rs/memories/write/templates/memories/stage_one_system_v2.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/memories/write/templates/memories/stage_one_system_v2.md) |
| `system` | `json` | [`codex-rs/models-manager/models.json`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/models-manager/models.json) |
| `system` | `raw` | [`codex-rs/models-manager/prompt.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/models-manager/prompt.md) |
| `context` | `raw` | [`codex-rs/prompts/templates/compact/prompt.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/compact/prompt.md) |
| `context` | `raw` | [`codex-rs/prompts/templates/compact/summary_prefix.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/compact/summary_prefix.md) |
| `review` | `raw` | [`codex-rs/prompts/templates/guardian/classifier_instructions.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/guardian/classifier_instructions.md) |
| `review` | `raw` | [`codex-rs/prompts/templates/guardian/node_repl_policy.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/guardian/node_repl_policy.md) |
| `review` | `raw` | [`codex-rs/prompts/templates/guardian/policy.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/guardian/policy.md) |
| `review` | `raw` | [`codex-rs/prompts/templates/guardian/policy_template.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/guardian/policy_template.md) |
| `modes` | `raw` | [`codex-rs/prompts/templates/permissions/approval_policy/never.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/permissions/approval_policy/never.md) |
| `modes` | `raw` | [`codex-rs/prompts/templates/permissions/approval_policy/never_full_access.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/permissions/approval_policy/never_full_access.md) |
| `modes` | `raw` | [`codex-rs/prompts/templates/permissions/approval_policy/on_request.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/permissions/approval_policy/on_request.md) |
| `modes` | `raw` | [`codex-rs/prompts/templates/permissions/approval_policy/on_request_rule_request_permission.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/permissions/approval_policy/on_request_rule_request_permission.md) |
| `modes` | `raw` | [`codex-rs/prompts/templates/permissions/approval_policy/unless_trusted.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/permissions/approval_policy/unless_trusted.md) |
| `modes` | `raw` | [`codex-rs/prompts/templates/permissions/approved_prefixes.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/permissions/approved_prefixes.md) |
| `modes` | `raw` | [`codex-rs/prompts/templates/permissions/sandbox_mode/danger_full_access.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/permissions/sandbox_mode/danger_full_access.md) |
| `modes` | `raw` | [`codex-rs/prompts/templates/permissions/sandbox_mode/read_only.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/permissions/sandbox_mode/read_only.md) |
| `modes` | `raw` | [`codex-rs/prompts/templates/permissions/sandbox_mode/workspace_write.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/permissions/sandbox_mode/workspace_write.md) |
| `execution` | `raw` | [`codex-rs/prompts/templates/persistent_mode.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/persistent_mode.md) |
| `modes` | `raw` | [`codex-rs/prompts/templates/realtime/backend_prompt.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/realtime/backend_prompt.md) |
| `modes` | `raw` | [`codex-rs/prompts/templates/realtime/realtime_end.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/realtime/realtime_end.md) |
| `modes` | `raw` | [`codex-rs/prompts/templates/realtime/realtime_start.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/realtime/realtime_start.md) |
| `review` | `raw` | [`codex-rs/prompts/templates/review/exit_interrupted.xml`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/review/exit_interrupted.xml) |
| `review` | `raw` | [`codex-rs/prompts/templates/review/exit_success.xml`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/review/exit_success.xml) |
| `review` | `raw` | [`codex-rs/prompts/templates/review/rubric.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/prompts/templates/review/rubric.md) |
| `system` | `raw` | [`codex-rs/protocol/src/prompts/base_instructions/default.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/protocol/src/prompts/base_instructions/default.md) |
| `skills` | `raw` | [`codex-rs/skills/src/assets/samples/create-statusline/SKILL.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/skills/src/assets/samples/create-statusline/SKILL.md) |
| `skills` | `raw` | [`codex-rs/skills/src/assets/samples/imagegen/SKILL.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/skills/src/assets/samples/imagegen/SKILL.md) |
| `skills` | `raw` | [`codex-rs/skills/src/assets/samples/match-settings-to-the-task/SKILL.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/skills/src/assets/samples/match-settings-to-the-task/SKILL.md) |
| `skills` | `raw` | [`codex-rs/skills/src/assets/samples/openai-docs/SKILL.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/skills/src/assets/samples/openai-docs/SKILL.md) |
| `skills` | `raw` | [`codex-rs/skills/src/assets/samples/review-agent/SKILL.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/skills/src/assets/samples/review-agent/SKILL.md) |
| `skills` | `raw` | [`codex-rs/skills/src/assets/samples/skill-creator/SKILL.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/skills/src/assets/samples/skill-creator/SKILL.md) |
| `skills` | `raw` | [`codex-rs/skills/src/assets/samples/skill-installer/SKILL.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/skills/src/assets/samples/skill-installer/SKILL.md) |
| `context` | `raw` | [`codex-rs/tui/assets/prompt_for_init_command.md`](https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/tui/assets/prompt_for_init_command.md) |

## Current coverage

- Coverage: `partial`.
- Pinned upstream version: `rust-v0.177.1` at commit `68bee04c62461278e97c4b88a9b04770aaa8539b`.
- 静态保存公开 Rust CLI 模板与模型消息配置；远程模型目录、运行时用户/开发者消息和本地 AGENTS.md 不在快照内。
- 模型 JSON 包含模型/模式/权限等嵌套变体；占位符保持原样，未运行 Rust/Askama 或调用模型。
- 按具体模板目录采集，未把源代码文档、测试快照或示例脚本当成提示词。

## Collection notes
The collector reads only these configured file paths from the pinned commit. It parses structured strings and templates as data and does not run the upstream agent. A source entry is a static template fragment; values supplied at runtime remain unresolved.

- 静态保存公开 Rust CLI 模板与模型消息配置；远程模型目录、运行时用户/开发者消息和本地 AGENTS.md 不在快照内。
- 模型 JSON 包含模型/模式/权限等嵌套变体；占位符保持原样，未运行 Rust/Askama 或调用模型。
- 按具体模板目录采集，未把源代码文档、测试快照或示例脚本当成提示词。
