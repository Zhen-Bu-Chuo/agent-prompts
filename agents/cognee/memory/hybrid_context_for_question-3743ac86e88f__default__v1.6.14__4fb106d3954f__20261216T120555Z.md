---
agent: cognee
prompt_id: hybrid_context_for_question-3743ac86e88f
module: memory
variant: default
upstream_repository: topoteretes/cognee
upstream_version: v1.6.14
package_name: null
package_version: null
source_ref: v1.6.14
source_commit: 4fb106d3954fd87fd437b7ca52db7a9d6bb98093
source_path: cognee/infrastructure/llm/prompts/hybrid_context_for_question.txt
source_symbol: document
source_lines:
- 1
- 5
source_permalink: https://github.com/topoteretes/cognee/blob/4fb106d3954fd87fd437b7ca52db7a9d6bb98093/cognee/infrastructure/llm/prompts/hybrid_context_for_question.txt#L1-L5
source_committed_at: '2026-12-16T00:20:29Z'
release_published_at: '2026-12-16T00:23:02Z'
fetched_at: '2026-12-16T12:05:55Z'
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
