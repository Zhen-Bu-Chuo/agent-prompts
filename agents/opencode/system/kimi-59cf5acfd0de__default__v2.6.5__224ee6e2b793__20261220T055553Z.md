---
agent: opencode
prompt_id: kimi-59cf5acfd0de
module: system
variant: default
upstream_repository: anomalyco/opencode
upstream_version: v2.6.5
package_name: null
package_version: null
source_ref: v2.6.5
source_commit: 224ee6e2b793f63aec5e52a31f3a96ae7349a738
source_path: packages/core/src/plugin/system-prompt/kimi.txt
source_symbol: document
source_lines:
- 1
- 1
source_permalink: https://github.com/anomalyco/opencode/blob/224ee6e2b793f63aec5e52a31f3a96ae7349a738/packages/core/src/plugin/system-prompt/kimi.txt#L1-L1
source_committed_at: '2026-12-19T20:30:27Z'
release_published_at: '2026-12-19T21:22:27Z'
fetched_at: '2026-12-20T05:55:53Z'
extractor_version: 1.0.3
content_sha256: 5e591fb680a81538180898a811c48cce0e4159817cffc3d77fb2f10bcbdff687
license: MIT
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
Handle known lookups and brief checks yourself unless asked to use a subagent. Once you start a subagent, wait for its result instead of repeating the same work yourself. When unsure whether to delegate, do the work directly.
