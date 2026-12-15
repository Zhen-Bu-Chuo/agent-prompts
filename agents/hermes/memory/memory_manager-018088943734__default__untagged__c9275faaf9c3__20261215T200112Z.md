---
agent: hermes
prompt_id: memory_manager-018088943734
module: memory
variant: default
upstream_repository: NousResearch/hermes-agent
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: c9275faaf9c33fcfcba3928d177b7b2cf5756705
source_path: agent/memory_manager.py
source_symbol: module.MemoryManager._prefetch_provider.1
source_lines:
- 436
- 437
source_permalink: https://github.com/NousResearch/hermes-agent/blob/c9275faaf9c33fcfcba3928d177b7b2cf5756705/agent/memory_manager.py#L436-L437
source_committed_at: '2026-12-15T20:00:25Z'
release_published_at: null
fetched_at: '2026-12-15T20:01:12Z'
extractor_version: 1.0.3
content_sha256: aa1c48940a7a460afa552261e59b1dd0485a50d6a91d6e6bc3d7e000e1a9e5fa
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
Memory provider '%s' prefetch timed out after %.1fs; the call keeps running in the background (later turns may skip it while the provider stays stuck)