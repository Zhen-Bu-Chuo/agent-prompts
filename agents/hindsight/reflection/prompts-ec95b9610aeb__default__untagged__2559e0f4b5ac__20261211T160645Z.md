---
agent: hindsight
prompt_id: prompts-ec95b9610aeb
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 2559e0f4b5acd30f11b7004d8d51101d11889b1f
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_chunk_claims_prompt.1
source_lines:
- 1135
- 1138
source_permalink: https://github.com/vectorize-io/hindsight/blob/2559e0f4b5acd30f11b7004d8d51101d11889b1f/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L1135-L1138
source_committed_at: '2026-12-11T15:21:44Z'
release_published_at: null
fetched_at: '2026-12-11T16:06:45Z'
extractor_version: 1.0.3
content_sha256: 9d26a76c942bbb77089037d99a8b093bd73582917d0cad638bd25ca26e3d4cb0
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---

## Instructions
List every claim in the retrieved data relevant to the question, one bullet per claim, each with its (mentioned_at: ...; occurred: ...; memory_ids: ...) provenance. Do not answer the question.