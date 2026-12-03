# Loomoya IDE

**English** | [中文](./README.zh-CN.md)

> The desktop AI IDE for Loomoya — one window for chat, plan → apply, guardrails and audit.

Loomoya IDE turns the methodology compiler into a GUI: it reads the rules your team already wrote
(`AGENTS.md`, `.cursor/rules/*.mdc`, `SKILL.md`, …), compiles them into runnable assets, and then
makes the assistant answer *inside* those rules — every change is pre-checked by the guardrails
that are `active`, every reply has to cite its source, and every action is written to the audit log.

## Download

See [Releases](https://github.com/loomoya/ide/releases).

| Platform | Package | Notes |
| --- | --- | --- |
| macOS (Apple Silicon) | `Loomoya-IDE-*-darwin-arm64-*.dmg` | ad-hoc signed — Gatekeeper will ask you to confirm on first open |
| Windows x64 | `Loomoya-IDE-*-win32-x64-slim-unsigned.zip` | portable, unzip and run; unsigned |

The `slim` packages do not bundle model weights. On first launch the IDE offers to download a
local model (about 2 GB) or you can sign in to use cloud models with the free credits.

## What's inside

- **Chat with citations** — answers must reference `file:line` from your methodology; uncited
  claims are dropped rather than shown as facts.
- **Plan → Apply** — the model only proposes a plan with diffs; writing to disk is an explicit
  action, re-checked against active guardrails before it happens.
- **Guardrails & audit** — `check`, `verify`, `audit`, `bench` and the review workflow are all
  reachable from the IDE and share one engine with the CLI.
- **Model routing** — local first, cloud when you need it; the capability contract decides what a
  model is allowed to do, not its name.

## Related repositories

| Repository | What it is |
| --- | --- |
| [loomoya/cli](https://github.com/loomoya/cli) | `loomoya-cli` — the engine, MIT-licensed |
| [loomoya/plugins](https://github.com/loomoya/plugins) | VS Code / JetBrains extensions and the LSP client |
| [loomoya/desk](https://github.com/loomoya/desk) | Electron shell for `loomoya ui` |

## License

The IDE application is proprietary; the CLI entry points and the bundled base methodology pack are
MIT. See [LICENSE](https://github.com/loomoya/cli/blob/main/LICENSE) for the split.

## Security

Please report vulnerabilities privately — see [SECURITY.md](./SECURITY.md).
