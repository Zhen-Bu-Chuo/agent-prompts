---
agent: opencode
prompt_id: kimi-59cf5acfd0de
module: system
variant: default
upstream_repository: anomalyco/opencode
upstream_version: v2.6.3
package_name: null
package_version: null
source_ref: v2.6.3
source_commit: af61279cc079a90a911258eea4d20790a4ad2ac7
source_path: packages/core/src/plugin/system-prompt/kimi.txt
source_symbol: document
source_lines:
- 1
- 1
source_permalink: https://github.com/anomalyco/opencode/blob/af61279cc079a90a911258eea4d20790a4ad2ac7/packages/core/src/plugin/system-prompt/kimi.txt#L1-L1
source_committed_at: '2026-12-17T19:28:15Z'
release_published_at: '2026-12-17T20:43:56Z'
fetched_at: '2026-12-18T06:16:18Z'
extractor_version: 1.0.3
content_sha256: 5e591fb680a81538180898a811c48cce0e4159817cffc3d77fb2f10bcbdff687
license: MIT
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
Handle known lookups and brief checks yourself unless asked to use a subagent. Once you start a subagent, wait for its result instead of repeating the same work yourself. When unsure whether to delegate, do the work directly.
