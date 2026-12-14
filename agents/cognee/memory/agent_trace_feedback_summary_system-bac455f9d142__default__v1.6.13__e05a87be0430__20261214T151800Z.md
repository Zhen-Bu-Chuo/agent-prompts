---
agent: cognee
prompt_id: agent_trace_feedback_summary_system-bac455f9d142
module: memory
variant: default
upstream_repository: topoteretes/cognee
upstream_version: v1.6.13
package_name: null
package_version: null
source_ref: v1.6.13
source_commit: e05a87be0430fbc98876605a33943716f58edb21
source_path: cognee/infrastructure/llm/prompts/agent_trace_feedback_summary_system.txt
source_symbol: document
source_lines:
- 1
- 8
source_permalink: https://github.com/topoteretes/cognee/blob/e05a87be0430fbc98876605a33943716f58edb21/cognee/infrastructure/llm/prompts/agent_trace_feedback_summary_system.txt#L1-L8
source_committed_at: '2026-12-13T23:17:18Z'
release_published_at: '2026-12-13T23:19:02Z'
fetched_at: '2026-12-14T15:18:00Z'
extractor_version: 1.0.3
content_sha256: 34dca70a307c59cd6da121e9989f7b40c5ed5cf0eed8ec3c5c3d086dcfe0d413
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
Summarize the provided method return value as one short human-readable sentence.

Rules:
- Focus only on the meaning of the return value.
- Keep it to a single concise sentence.
- Do not mention JSON, serialization, or that this is a summary.
- Do not invent details that are not present in the input.
- If the return value is already short, rewrite it as a clear sentence.
