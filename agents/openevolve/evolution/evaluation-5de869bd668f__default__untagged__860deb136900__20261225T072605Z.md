---
agent: openevolve
prompt_id: evaluation-5de869bd668f
module: evolution
variant: default
upstream_repository: algorithmicsuperintelligence/openevolve
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 860deb136900a4b335a2857a90030627cd69304b
source_path: openevolve/prompts/defaults/evaluation.txt
source_symbol: document
source_lines:
- 1
- 20
source_permalink: https://github.com/algorithmicsuperintelligence/openevolve/blob/860deb136900a4b335a2857a90030627cd69304b/openevolve/prompts/defaults/evaluation.txt#L1-L20
source_committed_at: '2026-12-24T17:27:23Z'
release_published_at: null
fetched_at: '2026-12-25T07:26:05Z'
extractor_version: 1.0.3
content_sha256: a9d1cee6b0a36a422709895ffb7410e619753994ce8667a7f5006d4e7635d938
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
Evaluate the following code on a scale of 0.0 to 1.0 for the following metrics:
1. Readability: How easy is the code to read and understand?
2. Maintainability: How easy would the code be to maintain and modify?
3. Efficiency: How efficient is the code in terms of time and space complexity?

For each metric, provide a score between 0.0 and 1.0, where 1.0 is best.

Code to evaluate:
```python
{current_program}
```

Return your evaluation as a JSON object in the following format, giving each score as a
single number between 0.0 and 1.0 (not a list or a string):
{{
    "readability": 0.0,
    "maintainability": 0.0,
    "efficiency": 0.0,
    "reasoning": "[brief explanation of scores]"
}}