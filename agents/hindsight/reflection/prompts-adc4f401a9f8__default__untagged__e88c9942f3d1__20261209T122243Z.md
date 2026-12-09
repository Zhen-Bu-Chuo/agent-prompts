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
source_commit: e88c9942f3d1b8940f9cdf2b79399bc25ba7a6d6
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.45
source_lines:
- 632
- 633
source_permalink: https://github.com/vectorize-io/hindsight/blob/e88c9942f3d1b8940f9cdf2b79399bc25ba7a6d6/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L632-L633
source_committed_at: '2026-12-09T11:36:30Z'
release_published_at: null
fetched_at: '2026-12-09T12:22:43Z'
extractor_version: 1.0.3
content_sha256: 955a9b35152a672ebd1351253f60d5f59daecb20e83297e61b0d548fe25daaf2
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
Call done() with a 'markdown' field holding the whole document: a '## ' heading per section, then its paragraphs, lists, tables or code fences.