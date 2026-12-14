---
agent: cognee
prompt_id: hybrid_context_for_question-3743ac86e88f
module: memory
variant: default
upstream_repository: topoteretes/cognee
upstream_version: v1.6.13
package_name: null
package_version: null
source_ref: v1.6.13
source_commit: e05a87be0430fbc98876605a33943716f58edb21
source_path: cognee/infrastructure/llm/prompts/hybrid_context_for_question.txt
source_symbol: document
source_lines:
- 1
- 5
source_permalink: https://github.com/topoteretes/cognee/blob/e05a87be0430fbc98876605a33943716f58edb21/cognee/infrastructure/llm/prompts/hybrid_context_for_question.txt#L1-L5
source_committed_at: '2026-12-13T23:17:18Z'
release_published_at: '2026-12-13T23:19:02Z'
fetched_at: '2026-12-14T15:18:00Z'
extractor_version: 1.0.3
content_sha256: 3eaefd704c3d134e45bc948199b8cbb52480b7454d2fc83971a42ef04ce11649
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
The question is: `{{ question }}`
Answer using this sectioned context. Do not use information outside the context.

Context:
`{{ context }}`
