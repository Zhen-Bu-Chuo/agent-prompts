---
agent: cognee
prompt_id: extract_entities_user-ad79f47bded0
module: memory
variant: default
upstream_repository: topoteretes/cognee
upstream_version: v1.6.12
package_name: null
package_version: null
source_ref: v1.6.12
source_commit: ceca6179974e606842d07c1c8f3d09a676303f78
source_path: cognee/infrastructure/llm/prompts/extract_entities_user.txt
source_symbol: document
source_lines:
- 1
- 3
source_permalink: https://github.com/topoteretes/cognee/blob/ceca6179974e606842d07c1c8f3d09a676303f78/cognee/infrastructure/llm/prompts/extract_entities_user.txt#L1-L3
source_committed_at: '2026-12-04T17:07:22Z'
release_published_at: '2026-12-04T17:22:01Z'
fetched_at: '2026-12-05T08:48:42Z'
extractor_version: 1.0.3
content_sha256: aef36697f0bb9db4b632c85587353368b216581bbdb0bf6d779d7efa3ba53e90
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
Extract key entities from this text:

{{ text }}
