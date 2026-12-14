---
agent: evolver
prompt_id: prompt-90c6d0c2efc5
module: evolution
variant: default
upstream_repository: EvoMap/evolver
upstream_version: v2.0.63
package_name: null
package_version: null
source_ref: v2.0.63
source_commit: 7caced52294898d57d1e96a5e1a7255f6521ce2d
source_path: packages/evolver-core/dist/exec/prompt.js
source_symbol: lines.10
source_lines:
- 35
- 35
source_permalink: https://github.com/EvoMap/evolver/blob/7caced52294898d57d1e96a5e1a7255f6521ce2d/packages/evolver-core/dist/exec/prompt.js#L35-L35
source_committed_at: '2026-12-14T09:07:08Z'
release_published_at: '2026-12-14T09:09:16Z'
fetched_at: '2026-12-14T15:18:04Z'
extractor_version: 1.0.3
content_sha256: 5b0411a8c12993e2fcf8cb4ce7ab5e1f6796ef36af10430ed2402df1a3d23ff4
license: GPL-3.0-or-later
source_kind: dynamic_template
extraction_notes: Raw JavaScript template body; escapes, expressions and nested templates are preserved without evaluation.
---
   Trigger: ${sanitize(warning.trigger.join(', '), 240)}