---
agent: gemini-cli
prompt_id: snippets-bb2803cf0ec8
module: context
variant: default
upstream_repository: google-gemini/gemini-cli
upstream_version: v0.74.0
package_name: null
package_version: null
source_ref: v0.74.0
source_commit: 1f9ca729b84e7ef536bb964110d99253fb11cd7e
source_path: packages/core/src/prompts/snippets.ts
source_symbol: globalMemoryBullet.113
source_lines:
- 864
- 865
source_permalink: https://github.com/google-gemini/gemini-cli/blob/1f9ca729b84e7ef536bb964110d99253fb11cd7e/packages/core/src/prompts/snippets.ts#L864-L865
source_committed_at: '2026-12-15T21:08:42Z'
release_published_at: '2026-12-15T21:16:30Z'
fetched_at: '2026-12-16T12:06:01Z'
extractor_version: 1.0.3
content_sha256: 4999b518625acd9831231173a8aecfdef1ca5db29ba068e366812bddebad9683
license: Apache-2.0
source_kind: dynamic_template
extraction_notes: Raw JavaScript template body; escapes, expressions and nested templates are preserved without evaluation.
---

  - **Global Personal Memory** (\`${options.globalMemoryPath}\`): Cross-project personal preferences and facts about the user that should follow them into every workspace (e.g. preferred testing framework across all projects, language preferences, coding-style defaults). Loaded automatically in every session. Keep entries concise and durable — never workspace-specific.