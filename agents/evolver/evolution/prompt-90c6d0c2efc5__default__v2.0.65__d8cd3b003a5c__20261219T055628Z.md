---
agent: evolver
prompt_id: prompt-90c6d0c2efc5
module: evolution
variant: default
upstream_repository: EvoMap/evolver
upstream_version: v2.0.65
package_name: null
package_version: null
source_ref: v2.0.65
source_commit: d8cd3b003a5cef5a56e9d6d2ef437c6156fa3b1e
source_path: packages/evolver-core/dist/exec/prompt.js
source_symbol: lines.10
source_lines:
- 35
- 35
source_permalink: https://github.com/EvoMap/evolver/blob/d8cd3b003a5cef5a56e9d6d2ef437c6156fa3b1e/packages/evolver-core/dist/exec/prompt.js#L35-L35
source_committed_at: '2026-12-18T16:02:25Z'
release_published_at: '2026-12-18T16:04:34Z'
fetched_at: '2026-12-19T05:56:28Z'
extractor_version: 1.0.3
content_sha256: 5b0411a8c12993e2fcf8cb4ce7ab5e1f6796ef36af10430ed2402df1a3d23ff4
license: GPL-3.0-or-later
source_kind: dynamic_template
extraction_notes: Raw JavaScript template body; escapes, expressions and nested templates are preserved without evaluation.
---
   Trigger: ${sanitize(warning.trigger.join(', '), 240)}