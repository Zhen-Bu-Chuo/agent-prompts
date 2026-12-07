---
agent: hermes
prompt_id: memory_manager-563883984741
module: memory
variant: default
upstream_repository: NousResearch/hermes-agent
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: af4f2ca802c8a506fabb9b0330d924fcb932b468
source_path: agent/memory_manager.py
source_symbol: module.MemoryManager._drain_sync_executor.1
source_lines:
- 959
- 960
source_permalink: https://github.com/NousResearch/hermes-agent/blob/af4f2ca802c8a506fabb9b0330d924fcb932b468/agent/memory_manager.py#L959-L960
source_committed_at: '2026-12-07T09:25:31Z'
release_published_at: null
fetched_at: '2026-12-07T09:29:00Z'
extractor_version: 1.0.3
content_sha256: e4c3748513ddfcd42622e969c9062d64766161f9747b3f914e8e09b6dda75dab
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
Memory shutdown drain timed out after %.2fs; abandoning %d queued memory write(s) and %d queued prefetch(es); %d active task(s) remain detached