---
agent: codex
prompt_id: approved_prefixes-1c9d0729b5f3
module: modes
variant: default
upstream_repository: openai/codex
upstream_version: rust-v0.178.0
package_name: null
package_version: null
source_ref: rust-v0.178.0
source_commit: 1009efd55b938f3e7c7e04d2ca19e4e54b2d389d
source_path: codex-rs/prompts/templates/permissions/approved_prefixes.md
source_symbol: document
source_lines:
- 1
- 2
source_permalink: https://github.com/openai/codex/blob/1009efd55b938f3e7c7e04d2ca19e4e54b2d389d/codex-rs/prompts/templates/permissions/approved_prefixes.md#L1-L2
source_committed_at: '2026-12-15T19:59:28Z'
release_published_at: '2026-12-15T22:13:51Z'
fetched_at: '2026-12-16T12:05:54Z'
extractor_version: 1.0.3
content_sha256: 2d37f635b9800903992a94062804e82ad10b9e7ee5c2d904b38c66c0717a217f
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
## Approved command prefixes
The following prefix rules have already been approved: {{ approved_prefixes }}
