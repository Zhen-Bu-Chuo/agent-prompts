---
agent: hindsight
prompt_id: prompts-adc4f401a9f8
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: v1.3.3
package_name: null
package_version: null
source_ref: v1.3.3
source_commit: b4d4232574d8c9065118b011e4aab92bb3ea6131
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.45
source_lines:
- 640
- 641
source_permalink: https://github.com/vectorize-io/hindsight/blob/b4d4232574d8c9065118b011e4aab92bb3ea6131/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L640-L641
source_committed_at: '2026-12-18T14:32:13Z'
release_published_at: '2026-12-18T15:01:27Z'
fetched_at: '2026-12-19T05:56:35Z'
extractor_version: 1.0.3
content_sha256: 955a9b35152a672ebd1351253f60d5f59daecb20e83297e61b0d548fe25daaf2
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
Call done() with a 'markdown' field holding the whole document: a '## ' heading per section, then its paragraphs, lists, tables or code fences.