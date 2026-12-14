---
agent: opencode
prompt_id: kimi-59cf5acfd0de
module: system
variant: default
upstream_repository: anomalyco/opencode
upstream_version: null
package_name: null
package_version: null
source_ref: dev
source_commit: 2e3ad81738ccdd59cb1f4d9455fba96b24e32757
source_path: packages/core/src/plugin/system-prompt/kimi.txt
source_symbol: document
source_lines:
- 1
- 1
source_permalink: https://github.com/anomalyco/opencode/blob/2e3ad81738ccdd59cb1f4d9455fba96b24e32757/packages/core/src/plugin/system-prompt/kimi.txt#L1-L1
source_committed_at: '2026-12-14T15:15:12Z'
release_published_at: null
fetched_at: '2026-12-14T15:18:31Z'
extractor_version: 1.0.3
content_sha256: 5e591fb680a81538180898a811c48cce0e4159817cffc3d77fb2f10bcbdff687
license: MIT
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
Handle known lookups and brief checks yourself unless asked to use a subagent. Once you start a subagent, wait for its result instead of repeating the same work yourself. When unsure whether to delegate, do the work directly.
