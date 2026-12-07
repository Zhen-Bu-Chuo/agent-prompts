# Gemini CLI prompt and mechanism sources

- Repository: [`google-gemini/gemini-cli`](https://github.com/google-gemini/gemini-cli)
- Selected release/branch: `v0.72.1`
- Commit: `dd310c7b1f60504c2e0776a1775379747937b52d`
- SPDX metadata: `Apache-2.0`
- Collection status: `supported`

## Selected source files

| Module | Extractor | Pinned source |
| --- | --- | --- |
| `context` | `js-strings` | [`packages/core/src/prompts/snippets.ts`](https://github.com/google-gemini/gemini-cli/blob/dd310c7b1f60504c2e0776a1775379747937b52d/packages/core/src/prompts/snippets.ts) |

## Current coverage

- Coverage: `supported`.
- Pinned upstream version: `v0.72.1` at commit `dd310c7b1f60504c2e0776a1775379747937b52d`.
- 按核心提示词模块筛选；项目/会话配置、用户规则、动态 MCP 工具清单和实际子代理消息取决于运行时。

## Collection notes
The collector reads only these configured file paths from the pinned commit. It parses structured strings and templates as data and does not run the upstream agent. A source entry is a static template fragment; values supplied at runtime remain unresolved.

- 按核心提示词模块筛选；项目/会话配置、用户规则、动态 MCP 工具清单和实际子代理消息取决于运行时。
