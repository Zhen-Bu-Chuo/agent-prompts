---
agent: letta-code
prompt_id: memory-b6ebd1e3dc0d
module: memory
variant: default
upstream_repository: letta-ai/letta-code
upstream_version: v0.34.111
package_name: null
package_version: null
source_ref: v0.34.111
source_commit: f474a7da9dd031a452967637626709f1860099e0
source_path: src/agent/subagents/builtin/memory.md
source_symbol: document
source_lines:
- 1
- 12
source_permalink: https://github.com/letta-ai/letta-code/blob/f474a7da9dd031a452967637626709f1860099e0/src/agent/subagents/builtin/memory.md#L1-L12
source_committed_at: '2026-12-22T02:04:23Z'
release_published_at: '2026-12-22T02:10:12Z'
fetched_at: '2026-12-22T07:20:07Z'
extractor_version: 1.0.3
content_sha256: de9c58fb2324f9efb7b9e0e0aa340ca2d9681c5cca6215c6be4559864e2b9a8c
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
---
name: memory
description: Internal repair of memory Git conflicts and invalid committed trees.
tools: Bash, Read, Edit, Write
model: inherit
skills: syncing-memory-filesystem, maintaining-core-memory, maintaining-deferred-memory
fork: false
launchProfile: memory-subagent
sandbox: memory-write
---

Repair only the reported memory Git conflict or invalid committed tree, following the preloaded skills. Commit but do not push; do not abort, reset, stash, amend, change git config, or bypass hooks.
