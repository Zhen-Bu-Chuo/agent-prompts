---
agent: hermes
prompt_id: memory_manager-f9d4b00200cd
module: memory
variant: default
upstream_repository: NousResearch/hermes-agent
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 8cbb007af2c207ee7c6a45018e43f4f7ee91bffa
source_path: agent/memory_manager.py
source_symbol: module.MemoryManager._call_unless_stalled.1
source_lines:
- 574
- 575
source_permalink: https://github.com/NousResearch/hermes-agent/blob/8cbb007af2c207ee7c6a45018e43f4f7ee91bffa/agent/memory_manager.py#L574-L575
source_committed_at: '2026-12-06T08:28:44Z'
release_published_at: null
fetched_at: '2026-12-06T08:34:22Z'
extractor_version: 1.0.3
content_sha256: 1ec89c0b8bec3968c08b1c6f7a51bba343e4ad05fb0dbd30524fa4bafb14710e
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
Memory provider '%s' has %d background calls stuck for over %.0fs (%d in flight); skipping its sync/prefetch until it recovers (%d skipped)