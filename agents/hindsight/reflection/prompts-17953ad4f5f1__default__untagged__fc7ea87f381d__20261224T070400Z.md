---
agent: hindsight
prompt_id: prompts-17953ad4f5f1
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: fc7ea87f381ddba852e4038da6d8fb1539415ec7
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_reduce_prompt.2
source_lines:
- 1179
- 1183
source_permalink: https://github.com/vectorize-io/hindsight/blob/fc7ea87f381ddba852e4038da6d8fb1539415ec7/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L1179-L1183
source_committed_at: '2026-12-23T21:02:23Z'
release_published_at: null
fetched_at: '2026-12-24T07:04:00Z'
extractor_version: 1.0.3
content_sha256: c20a02ab0508c0c8ad14a658078dc04263c5f2e0226c5daa4c728dea9d1dee67
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---

## Instructions
When claims about the same fact conflict, the claim with the LATEST mentioned_at date is authoritative — later statements supersede earlier ones, regardless of which section they appear in. If equally-recent claims disagree and nothing resolves them, say so explicitly rather than picking one.

