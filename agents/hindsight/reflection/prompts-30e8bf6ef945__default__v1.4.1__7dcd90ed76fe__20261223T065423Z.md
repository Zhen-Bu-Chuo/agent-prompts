---
agent: hindsight
prompt_id: prompts-30e8bf6ef945
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: v1.4.1
package_name: null
package_version: null
source_ref: v1.4.1
source_commit: 7dcd90ed76fe565b22fbc47a520b71963196f09f
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module._fit_structured_delta_prompt_parts.fixed.1
source_lines:
- 1557
- 1563
source_permalink: https://github.com/vectorize-io/hindsight/blob/7dcd90ed76fe565b22fbc47a520b71963196f09f/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L1557-L1563
source_committed_at: '2026-12-22T13:37:38Z'
release_published_at: '2026-12-22T14:01:13Z'
fetched_at: '2026-12-23T06:54:23Z'
extractor_version: 1.0.3
content_sha256: 71e2793e0388c4a7e041c88d0f8032d3f9185e1f8e0a1e0a575028ec56a78d68
license: MIT
source_kind: dynamic_template
extraction_notes: Static Python f-string source; expressions are preserved and have not been evaluated.
---
## Topic\n{source_query}\n\n"
        f"## CURRENT DOCUMENT (apply ops to this; copy section and block ids from it verbatim)\n"
        f"```json\n\n```\n\n"
        f"## CANDIDATE SLOT (the retraction prompt's still-supported facts)\n\n"
        f"## SUPPORTING FACTS (recorded since last refresh — integrate what the document does not already say)\n"
        f"{budget_hint}\n\n"
        f"{task_footer}