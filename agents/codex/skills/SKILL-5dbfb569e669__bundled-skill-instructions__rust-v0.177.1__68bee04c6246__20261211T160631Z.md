---
agent: codex
prompt_id: SKILL-5dbfb569e669
module: skills
variant: bundled-skill-instructions
upstream_repository: openai/codex
upstream_version: rust-v0.177.1
package_name: null
package_version: null
source_ref: rust-v0.177.1
source_commit: 68bee04c62461278e97c4b88a9b04770aaa8539b
source_path: codex-rs/skills/src/assets/samples/match-settings-to-the-task/SKILL.md
source_symbol: document
source_lines:
- 1
- 18
source_permalink: https://github.com/openai/codex/blob/68bee04c62461278e97c4b88a9b04770aaa8539b/codex-rs/skills/src/assets/samples/match-settings-to-the-task/SKILL.md#L1-L18
source_committed_at: '2026-12-11T02:33:27Z'
release_published_at: '2026-12-11T05:52:49Z'
fetched_at: '2026-12-11T16:06:31Z'
extractor_version: 1.0.3
content_sha256: 4d901c4364191f7c79525ee7e8ab38807d5f3e9ec5b0aedc8340fbf6824bd901
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
---
name: match-settings-to-the-task
description: Adjust your own Codex settings to match the task. Use when the user asks for a settings change or their goals for depth, speed, cost, or parallel work may call for one.
---

Check `tools.codex_settings__list({})` against the task. Skip advice if your settings fit. If a requested change is unavailable, explain and continue.

Weigh depth against speed. Count only tasks that need to run together. When asked only for a plan, offer changes without starting workers.

For a requested change or clear mismatch, explain the benefit and downside in a progress update. Propose only the needed `updatable` fields in one call. Let the form explain the choices. Flag any mismatch with the requested duration.

```js
const reply = tools.codex_settings__update(changes);
await yield_control();
text(await reply);
```

Keep working. Collect the result with `wait`. Respect refusals. Report what changed, for how long, and whether it was saved.
