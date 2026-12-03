# Loomoya IDE

[English](./README.md) | **中文**

> Loomoya 的桌面 AI IDE —— 对话、计划 → 应用、护栏与审计都在同一个窗口里。

Loomoya IDE 把方法论编译器做成图形界面：读进团队现有的规矩文件
（`AGENTS.md`、`.cursor/rules/*.mdc`、`SKILL.md`……），编译成可运行资产，
然后让助手**在规矩之内**回答 —— 每次改动先过一遍 `active` 护栏，每条结论必须回引出处，
每次动作都写进审计日志。

## 下载

见 [Releases](https://github.com/loomoya/ide/releases)。

| 平台 | 包 | 说明 |
| --- | --- | --- |
| macOS（Apple Silicon） | `Loomoya-IDE-*-darwin-arm64-*.dmg` | ad-hoc 签名，首次打开需在 Gatekeeper 里确认 |
| Windows x64 | `Loomoya-IDE-*-win32-x64-slim-unsigned.zip` | 绿色版，解压即用；未签名 |

`slim` 包不内置模型权重。首次启动时可以直接下载本地模型（约 2 GB），
或登录云端账号，用注册赠送的免费额度跑云端模型。

## 里面有什么

- **带出处的对话** —— 回答必须引用方法论里的 `文件:行号`，对不上就丢弃，不把无出处的话当结论。
- **计划 → 应用** —— 模型只产出带 diff 的计划，写盘是显式动作，写前再跑一遍 active 护栏。
- **护栏与审计** —— `check` / `verify` / `audit` / `bench` 与评审流都能在 IDE 里用，和 CLI 共享同一套引擎。
- **模型路由** —— 本地优先、需要时上云；由能力契约决定模型能做什么，而不是模型名字。

## 相关仓库

| 仓库 | 内容 |
| --- | --- |
| [loomoya/cli](https://github.com/loomoya/cli) | `loomoya-cli` —— 引擎本体，MIT 开源 |
| [loomoya/plugins](https://github.com/loomoya/plugins) | VS Code / JetBrains 扩展与 LSP 客户端 |
| [loomoya/desk](https://github.com/loomoya/desk) | `loomoya ui` 的 Electron 桌面壳 |

## 授权

IDE 应用闭源商业授权；CLI 入口与随包的出厂方法论包为 MIT。分界见
[LICENSE](https://github.com/loomoya/cli/blob/main/LICENSE)。

## 安全

漏洞请私下报告，见 [SECURITY.md](./SECURITY.md)。
