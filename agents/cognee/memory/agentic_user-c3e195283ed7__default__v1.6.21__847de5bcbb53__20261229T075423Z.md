---
agent: cognee
prompt_id: agentic_user-c3e195283ed7
module: memory
variant: default
upstream_repository: topoteretes/cognee
upstream_version: v1.6.21
package_name: null
package_version: null
source_ref: v1.6.21
source_commit: 847de5bcbb5371ed49cb460c3308b83f1a28ba8a
source_path: cognee/infrastructure/llm/prompts/agentic_user.txt
source_symbol: document
source_lines:
- 1
- 9
source_permalink: https://github.com/topoteretes/cognee/blob/847de5bcbb5371ed49cb460c3308b83f1a28ba8a/cognee/infrastructure/llm/prompts/agentic_user.txt#L1-L9
source_committed_at: '2026-12-28T20:52:22Z'
release_published_at: '2026-12-28T21:00:58Z'
fetched_at: '2026-12-29T07:54:23Z'
extractor_version: 1.0.3
content_sha256: 8f36d7cbe2a38a799cba1baa3e6b3e574d2559dc6238532b23e65d87ffc95ff8
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
Question: `{{ question }}`

Current context (memory, skills, tools, and any prior tool results):
{{ context }}

Emit exactly one valid JSON object matching AgentStep.
Rules:
- Set exactly one of `tool_call` or `final_answer`.
- Do not wrap JSON in Markdown or code fences.
