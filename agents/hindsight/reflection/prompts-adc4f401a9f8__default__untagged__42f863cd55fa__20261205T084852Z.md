---
agent: hindsight
prompt_id: prompts-adc4f401a9f8
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 42f863cd55fad35c5cc4dbeeaad2cdf2197a3a24
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.45
source_lines:
- 615
- 616
source_permalink: https://github.com/vectorize-io/hindsight/blob/42f863cd55fad35c5cc4dbeeaad2cdf2197a3a24/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L615-L616
source_committed_at: '2026-12-04T16:25:33Z'
release_published_at: null
fetched_at: '2026-12-05T08:48:52Z'
extractor_version: 1.0.3
content_sha256: 955a9b35152a672ebd1351253f60d5f59daecb20e83297e61b0d548fe25daaf2
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
Call done() with a 'markdown' field holding the whole document: a '## ' heading per section, then its paragraphs, lists, tables or code fences.