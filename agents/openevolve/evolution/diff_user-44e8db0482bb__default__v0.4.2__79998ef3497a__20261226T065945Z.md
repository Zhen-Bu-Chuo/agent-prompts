---
agent: openevolve
prompt_id: diff_user-44e8db0482bb
module: evolution
variant: default
upstream_repository: algorithmicsuperintelligence/openevolve
upstream_version: v0.4.2
package_name: null
package_version: null
source_ref: v0.4.2
source_commit: 79998ef3497a1c24c8bfea2007cb8cb286992477
source_path: openevolve/prompts/defaults/diff_user.txt
source_symbol: document
source_lines:
- 1
- 46
source_permalink: https://github.com/algorithmicsuperintelligence/openevolve/blob/79998ef3497a1c24c8bfea2007cb8cb286992477/openevolve/prompts/defaults/diff_user.txt#L1-L46
source_committed_at: '2026-12-25T19:40:37Z'
release_published_at: '2026-12-25T19:43:13Z'
fetched_at: '2026-12-26T06:59:45Z'
extractor_version: 1.0.3
content_sha256: 3fcfc9592b4f019eb07085b0c02855a0218007df15e3e6adeb301deff4124be7
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
# Current Program Information
- Fitness: {fitness_score}
- Feature coordinates: {feature_coords}
- Focus areas: {improvement_areas}

{artifacts}

# Program Evolution History
{evolution_history}

# Current Program
```{language}
{current_program}
```

# Task
Suggest improvements to the program that will improve its FITNESS SCORE.
The system maintains diversity across these dimensions: {feature_dimensions}
Different solutions with similar fitness but different features are valuable.

You MUST use the exact SEARCH/REPLACE diff format shown below to indicate changes:

<<<<<<< SEARCH
# Original code to find and replace (must match exactly)
=======
# New replacement code
>>>>>>> REPLACE

Example of valid diff format:
<<<<<<< SEARCH
for i in range(m):
    for j in range(p):
        for k in range(n):
            C[i, j] += A[i, k] * B[k, j]
=======
# Reorder loops for better memory access pattern
for i in range(m):
    for k in range(n):
        for j in range(p):
            C[i, j] += A[i, k] * B[k, j]
>>>>>>> REPLACE

You can suggest multiple changes. Each SEARCH section must exactly match code in the current program.
Be thoughtful about your changes and explain your reasoning thoroughly.

IMPORTANT: Do not rewrite the entire program - focus on targeted improvements.