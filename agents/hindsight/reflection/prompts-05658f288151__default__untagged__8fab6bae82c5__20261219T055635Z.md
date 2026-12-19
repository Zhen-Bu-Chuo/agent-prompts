---
agent: hindsight
prompt_id: prompts-05658f288151
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 8fab6bae82c5f10056434c5b014df2dbd7fc7b5c
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_structured_delta_prompt.budget_hint.1
source_lines:
- 1704
- 1708
source_permalink: https://github.com/vectorize-io/hindsight/blob/8fab6bae82c5f10056434c5b014df2dbd7fc7b5c/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L1704-L1708
source_committed_at: '2026-12-19T00:54:58Z'
release_published_at: null
fetched_at: '2026-12-19T05:56:35Z'
extractor_version: 1.0.3
content_sha256: 1cdf470cb93871906543963384ccde4519c9539807a8ca465a453eb37978f1f2
license: MIT
source_kind: dynamic_template
extraction_notes: Static Python f-string source; expressions are preserved and have not been evaluated.
---
\n\n## Output budget\n"
            f"Your JSON response must fit within ~{max_output_tokens} tokens. If you "
            "would need more than this to express every change, emit the highest-"
            "leverage edits first and drop the rest — a truncated response parses as "
            "nothing and loses every change, while a short one keeps the ones you sent.