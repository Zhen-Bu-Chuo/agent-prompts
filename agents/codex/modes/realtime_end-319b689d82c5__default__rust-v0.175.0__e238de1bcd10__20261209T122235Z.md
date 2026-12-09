---
agent: codex
prompt_id: realtime_end-319b689d82c5
module: modes
variant: default
upstream_repository: openai/codex
upstream_version: rust-v0.175.0
package_name: null
package_version: null
source_ref: rust-v0.175.0
source_commit: e238de1bcd1053af0d24da373a37391f5dd4df63
source_path: codex-rs/prompts/templates/realtime/realtime_end.md
source_symbol: document
source_lines:
- 1
- 3
source_permalink: https://github.com/openai/codex/blob/e238de1bcd1053af0d24da373a37391f5dd4df63/codex-rs/prompts/templates/realtime/realtime_end.md#L1-L3
source_committed_at: '2026-12-09T00:10:34Z'
release_published_at: '2026-12-09T01:53:45Z'
fetched_at: '2026-12-09T12:22:35Z'
extractor_version: 1.0.3
content_sha256: 95dbde1501871117f96d45f95cb501abbbc25464eab1ae5ed689e110e1849036
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
Realtime conversation ended.

Subsequent user input will return to typed text rather than transcript-style text. Do not assume recognition errors or missing punctuation once realtime has ended. Resume normal chat behavior.
