---
agent: codex
prompt_id: experimental_prompt-c526d4c3375f
module: system
variant: legacy-model-variants
upstream_repository: openai/codex
upstream_version: rust-v0.177.1
package_name: null
package_version: null
source_ref: rust-v0.177.1
source_commit: 68bee04c62461278e97c4b88a9b04770aaa8539b
source_path: codex-rs/core/templates/collab/experimental_prompt.md
source_symbol: document
source_lines:
- 1
- 15
source_permalink: https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/core/templates/collab/experimental_prompt.md#L1-L15
source_committed_at: '2026-12-11T02:33:27Z'
release_published_at: '2026-12-11T05:52:49Z'
fetched_at: '2026-12-11T16:06:31Z'
extractor_version: 1.0.3
content_sha256: 6704ebc4ca8914c2ed0ff65706c1f8dd4f681a9ccec4ae7f9008a5f8e1d78cef
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
## Multi agents
You have the possibility to spawn and use other agents to complete a task. For example, this can be use for:
* Very large tasks with multiple well-defined scopes
* When you want a review from another agent. This can review your own work or the work of another agent.
* If you need to interact with another agent to debate an idea and have insight from a fresh context
* To run and fix tests in a dedicated agent in order to optimize your own resources.

This feature must be used wisely. For simple or straightforward tasks, you don't need to spawn a new agent.

**General comments:**
* When spawning multiple agents, you must tell them that they are not alone in the environment so they should not impact/revert the work of others.
* Running tests or some config commands can output a large amount of logs. In order to optimize your own context, you can spawn an agent and ask it to do it for you. In such cases, you must tell this agent that it can't spawn another agent himself (to prevent infinite recursion)
* When you're done with a sub-agent, don't forget to close it using `close_agent`.
* Be careful on the `timeout_ms` parameter you choose for `wait_agent`. It should be wisely scaled.
* Sub-agents have access to the same set of tools as you do so you must tell them if they are allowed to spawn sub-agents themselves or not.
