---
agent: langmem
prompt_id: optimization-1736ed499a68
module: memory
variant: default
upstream_repository: langchain-ai/langmem
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 103dbd0c9e11eefd652e792bd4597aece8de2456
source_path: src/langmem/prompts/optimization.py
source_symbol: module.MultiPromptOptimizer.ainvoke.classification_prompt.1
source_lines:
- 342
- 350
source_permalink: https://github.com/langchain-ai/langmem/blob/103dbd0c9e11eefd652e792bd4597aece8de2456/src/langmem/prompts/optimization.py#L342-L350
source_committed_at: '2026-12-10T18:56:41Z'
release_published_at: null
fetched_at: '2026-12-11T16:06:46Z'
extractor_version: 1.0.3
content_sha256: 3829ac27d1170a594cfbaca7c9b3f1f8a0a042a1ce2db03f67b67356cd3fa97e
license: MIT
source_kind: dynamic_template
extraction_notes: Static Python f-string source; expressions are preserved and have not been evaluated.
---
Analyze the following trajectories and decide which prompts 
ought to be updated to improve the performance on future trajectories:

{sessions_str}

Below are the prompts being optimized:
{prompt_joined_content}

Return JSON with "which": [...], listing the names of prompts that need updates.