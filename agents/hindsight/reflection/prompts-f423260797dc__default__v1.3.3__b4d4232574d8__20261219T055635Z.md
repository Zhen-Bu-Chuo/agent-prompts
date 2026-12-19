---
agent: hindsight
prompt_id: prompts-f423260797dc
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: v1.3.3
package_name: null
package_version: null
source_ref: v1.3.3
source_commit: b4d4232574d8c9065118b011e4aab92bb3ea6131
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module._DOCUMENT_SHAPE_INSTRUCTIONS.1
source_lines:
- 1048
- 1054
source_permalink: https://github.com/vectorize-io/hindsight/blob/b4d4232574d8c9065118b011e4aab92bb3ea6131/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L1048-L1054
source_committed_at: '2026-12-18T14:32:13Z'
release_published_at: '2026-12-18T15:01:27Z'
fetched_at: '2026-12-19T05:56:35Z'
extractor_version: 1.0.3
content_sha256: d35d79bc037147a42c731b1a865886b58a3b9ee1e5779362cef20af02cbed4f2
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---

## Document shape
- Only an opening summary may come before the first heading. Everything after it sits under a real '## ' heading.
- Items of one kind (bugs, releases, customers, components) go under ONE heading together — never a heading per item, and never items left after the summary without a heading.
- Write a list with no blank lines between its items ('- a\n- b\n- c'): a blank line splits it into separate lists.