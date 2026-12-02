# Tidy Byte Tools plugins for Claude Code

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/tidybytetools/claude-plugins/blob/main/LICENSE)
[![Tests](https://github.com/tidybytetools/claude-plugins/actions/workflows/validate.yml/badge.svg)](https://github.com/tidybytetools/claude-plugins/actions/workflows/validate.yml)

One place to install all our free Claude Code plugins. Every plugin is MIT licensed, lives in its own repo with tests, and is read-first: none of them pre-approves editing, pushing or deleting.

## Add the catalog

```
/plugin marketplace add tidybytetools/claude-plugins
```

Then install what you want:

| Plugin | What it does | Install |
|---|---|---|
| [`anti-slop-rules`](https://github.com/tidybytetools/anti-slop-rules) | 12 plain-writing rules and a de-slop skill so agents write READMEs, docs, commits and PR text in plain words. | `/plugin install anti-slop-rules@tidybytetools` |
| [`agent-cost-saver`](https://github.com/tidybytetools/agent-cost-saver) | Audit what Claude Code, Cursor and Codex load on every request (CLAUDE.md, AGENTS.md, rules, MCP servers) and get a ranked fix list. Read-only. | `/plugin install agent-cost-saver@tidybytetools` |
| [`json-repair-skill`](https://github.com/tidybytetools/json-repair-skill) | Repair broken JSON from AI chats and exports: trailing commas, smart quotes, comments, unquoted keys, fences, missing brackets. | `/plugin install json-repair-skill@tidybytetools` |
| [`claude-code-commands`](https://github.com/tidybytetools/claude-code-commands) | 8 read-first slash commands (/explain-repo, /review-diff, /handoff and more), a CLAUDE.md template and the .claude folder map. | `/plugin install claude-code-commands@tidybytetools` |
| [`n8n-lint`](https://github.com/tidybytetools/n8n-lint) | Lint n8n workflow JSON (27 rules) and look up 572 real node types so agents stop inventing them. | `/plugin install n8n-lint@tidybytetools` |
| [`agent-safety-lite`](https://github.com/tidybytetools/agent-safety-lite) | 12-check scan of Claude Code / Cursor setups for leaked secrets, Bash(*) permissions and unsafe hooks. | `/plugin install agent-safety-lite@tidybytetools` |

Update later with `/plugin marketplace update tidybytetools`.

## Other free tools
- Free command-line and MCP tools (JSON shaper, PDF tables, doc to Markdown, Markdown chunker, link check): https://github.com/tidybytetools/tidy-byte-tools
- Production readiness lite (15 checks before you ship): https://github.com/tidybytetools/production-readiness-lite
- n8n harden lite (header-auth webhook + 4-rule linter): https://github.com/tidybytetools/n8n-harden-lite

## Paid kits (optional)
The free plugins stand on their own. If you want more, the bigger kits are on Gumroad: https://tidybyte.gumroad.com

Made by Tidy Byte Tools · https://tidybytetools.com
