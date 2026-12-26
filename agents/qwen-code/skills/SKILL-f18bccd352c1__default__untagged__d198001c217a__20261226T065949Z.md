---
agent: qwen-code
prompt_id: SKILL-f18bccd352c1
module: skills
variant: default
upstream_repository: QwenLM/qwen-code
upstream_version: null
package_name: null
package_version: null
source_ref: main
source_commit: d198001c217a5847014a6591c5bc10c0f0c57630
source_path: .qwen/skills/prepare-pr/SKILL.md
source_symbol: document
source_lines:
- 1
- 55
source_permalink: https://github.com/QwenLM/qwen-code/blob/d198001c217a5847014a6591c5bc10c0f0c57630/.qwen/skills/prepare-pr/SKILL.md#L1-L55
source_committed_at: '2026-12-26T06:44:35Z'
release_published_at: null
fetched_at: '2026-12-26T06:59:49Z'
extractor_version: 1.0.3
content_sha256: 9ebfdbb6a1621f797d7ef777fe95c9d470f77f47c89db2c75583de79e76f6cdc
license: Apache-2.0
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
---
name: prepare-pr
description: Draft PR title and body files from the branch diff without pushing or opening a PR.
argument-hint: '<output-dir> [issue-number]'
allowedTools:
  - read_file
  - write_file
  - grep_search
  - glob
  - run_shell_command
---

# Prepare PR

Create PR metadata files only. Do not push, comment, or run `gh pr create`.

## Inputs

- Output directory: default `/tmp/autofix`
- Issue number: from the argument, `ISSUE`, or the current branch name

## Required Outputs

Write:

- `<output-dir>/pr-title.txt`
- `<output-dir>/pr-body.md`

## Workflow

1. Inspect the current branch diff with `git diff origin/main...HEAD` and recent commit message with `git log -1 --pretty=%B`.
2. Read `<output-dir>/e2e-report.md` if it exists.
3. Read `.github/pull_request_template.md`.
4. Write a Conventional Commit style title to `pr-title.txt`.
5. Fill the repository PR template in place and write it to `pr-body.md`.

## PR Body Rules

- Keep every template section heading exactly as written.
- Do not replace template headings with `Summary`, `Root Cause`, `Fix`, or `Tests`.
- Use prose for motivation and changes; avoid file-by-file implementation notes unless needed for reviewer clarity.
- Include a useful Reviewer Test Plan with concrete behavior to verify.
- Fill `Evidence (Before & After)` with concise before/after behavior or `N/A` for non-UI changes.
- Mark tested OS rows honestly. For Linux-only CI verification, mark Linux tested and macOS/Windows not tested.
- Include risk, out-of-scope, and breaking-change notes.
- Add `Fixes #<issue-number>` under `Linked Issues` when an issue number is known.
- Keep the `<details><summary>中文说明</summary>` section and translate the English body into Chinese there.
- Do not hard-wrap paragraphs or list items at a fixed column width.

## Common Mistakes

- Writing a free-form PR body instead of filling the template.
- Claiming checks passed when they were not run.
- Omitting the Chinese details section.
- Using closing keywords for unrelated issues.
