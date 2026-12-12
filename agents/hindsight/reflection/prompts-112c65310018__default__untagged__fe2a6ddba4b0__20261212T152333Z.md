---
agent: hindsight
prompt_id: prompts-112c65310018
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: fe2a6ddba4b05af7a0acced50cc207bcc97ec001
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_structured_delta_prompt.1
source_lines:
- 1736
- 1741
source_permalink: https://github.com/vectorize-io/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L1736-L1741
source_committed_at: '2026-12-11T17:20:06Z'
release_published_at: null
fetched_at: '2026-12-12T15:23:33Z'
extractor_version: 1.0.3
content_sha256: a69e22cc47e31c5bfb0a47494426285ade493daac899bb60cc70fbd893c369cf
license: MIT
source_kind: dynamic_template
extraction_notes: Static Python f-string source; expressions are preserved and have not been evaluated.
---
## Topic\n{source_query}\n\n"
        f"## CURRENT DOCUMENT (apply ops to this; copy section and block ids from it verbatim)\n"
        f"```json\n{fitted.document_json}\n```\n\n"
        f"## SUPPORTING FACTS (recorded since last refresh — integrate what the document does not already say)\n{fitted.facts}"
        f"{document_hint}{budget_hint}{truncation_note}\n\n"
        f"{task_footer}