---
agent: hermes
prompt_id: memory_manager-92d5ed0ed51f
module: memory
variant: default
upstream_repository: NousResearch/hermes-agent
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: 1a58f0916756f0d91688f363e3fba24e8f45ae8e
source_path: agent/memory_manager.py
source_symbol: module.MemoryManager.add_provider.1
source_lines:
- 293
- 296
source_permalink: https://github.com/NousResearch/hermes-agent/blob/1a58f0916756f0d91688f363e3fba24e8f45ae8e/agent/memory_manager.py#L293-L296
source_committed_at: '2026-12-20T04:08:06Z'
release_published_at: null
fetched_at: '2026-12-20T05:55:44Z'
extractor_version: 1.0.3
content_sha256: 34b0662d168a5aa2c5d99b7aa24241668a45e97bad410001a58dd88f5d3a8a96
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
Rejected memory provider '%s' — external provider '%s' is already registered. Only one external memory provider is allowed at a time. Configure which one via memory.provider in config.yaml.