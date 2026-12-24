---
agent: hindsight
prompt_id: prompts-9323e5adf37f
module: reflection
variant: default
upstream_repository: vectorize-io/hindsight
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: fc7ea87f381ddba852e4038da6d8fb1539415ec7
source_path: hindsight-api-slim/hindsight_api/engine/reflect/prompts.py
source_symbol: module.build_system_prompt_for_tools.5
source_lines:
- 335
- 335
source_permalink: https://github.com/vectorize-io/hindsight/blob/fc7ea87f381ddba852e4038da6d8fb1539415ec7/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L335-L335
source_committed_at: '2026-12-23T21:02:23Z'
release_published_at: null
fetched_at: '2026-12-24T07:04:00Z'
extractor_version: 1.0.3
content_sha256: 000d49652d486beb3d6068140da1bc1cbec6c055d5347c2c5f360a55232af026
license: MIT
source_kind: static_template
extraction_notes: Python string decoded by the AST parser; upstream code was not executed.
---
A DECISION is different from a state. When the record holds a decision with its rationale (what was decided and why) and a later record changes the same thing WITHOUT stating a reason that overturns that decision (a refactor, a 'simplification', a cleanup, a performance change), the later record does NOT supersede the decision: report the decision as the standing one, and report the later change as a departure from it. Only a later record that itself decides, with its own rationale, replaces an earlier decision. Example: 'Invoices are due net-30; finance chose it for cash flow' (March) and 'cleanup: simplify billing config, terms = net-45' (May) → the rule is net-30; the May cleanup is a change that departed from it, NOT the rule. Likewise a record that only describes what the code does now (a function 'uses' some key, a value 'is set to' X) states no decision: however recent, it never replaces a stated rule — report the rule, and the code as departing from it.