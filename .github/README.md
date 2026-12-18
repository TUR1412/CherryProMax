<p align="center"><a href="https://github.com/TUR1412"><img src="https://github.com/TUR1412.png?size=128" width="72" height="72" alt="TUR1412"></a></p>
<h1 align="center">CherryProMax</h1>
<p align="center"><strong>Cherry Studio 功能开发与 PR 维护仓库</strong><br>Feature branches for upstream contributions</p>
<p align="center">维护者 <a href="https://github.com/TUR1412">TUR1412</a> · <a href="https://github.com/TUR1412/CherryProMax/compare/main...feature/model-retry">本分支差异</a> · <a href="https://github.com/CherryHQ/cherry-studio">上游项目</a></p>

## 仓库用途

这个 Fork 用于保存我对 Cherry Studio 的源码级功能修改、回归测试和后续 PR 准备，不作为独立桌面客户端发行仓库。

- `main`：保持为上游同步分支，只用于跟进 CherryHQ/cherry-studio 的官方源码，不放个人功能、不直接在这里开发。
- `feature/*`：每一个功能单独一个分支，用于开发、测试、展示差异，以及后续向官方提交 PR。
- `CherryPlus`：实际使用和发布的 Windows 本地补丁版，独立维护，不把安装器和补丁产物混进这个 Fork。

当前分支：`feature/model-retry`，集中处理模型请求重试、备用密钥回退、冷却策略和失败信息脱敏。

## 本分支做了什么

| 发生了什么 | 这份源码中的处理 |
| :--- | :--- |
| 选好备用密钥后，它被停用、替换或删除 | 懒加载期间及激活前复核。跳过不再可用的候选项，按原顺序寻找下一把，不切换到无法核实的路由。 |
| 服务端规定了等待时间 | 对可重试的请求，遵守 `Retry-After` 和 `Retry-After-Ms` 的较长值。明确禁止重试时，不再切换凭据、修复参数或改用其他模型。 |
| 失败信息带有请求片段 | 重试原因只使用 HTTP 状态码或固定分类。重试模块不把原始错误消息复制到状态卡片和失败摘要，调用方仍收到原始异常。 |

[重试源码](../src/main/ai/runtime/aiSdk/retry/) · [测试用例](../src/main/ai/runtime/aiSdk/retry/__tests__/) · [行为边界](../docs/dev/references/ai/model-retry.md) · [开发环境](../docs/dev/contrib/development.md)

## 与 CherryPlus 的区别

[CherryPlus](https://github.com/TUR1412/CherryPlus) 是 TUR1412 单独维护的 Windows 补丁发布仓库。CherryProMax 只保留源码功能分支，不存放补丁安装器、ASAR 产物、真实密钥、日志、数据库或本机配置。

## English

**CherryProMax is a source-level feature and PR preparation fork maintained by [TUR1412](https://github.com/TUR1412).** The `main` branch tracks upstream Cherry Studio. Each `feature/*` branch contains one focused change for review and possible upstream contribution.

The current `feature/model-retry` branch revalidates replacement credentials, respects explicit retry directives and limits error details in retry status and logs. [CherryPlus](https://github.com/TUR1412/CherryPlus) remains the separate Windows patch release project. This fork is not an independent desktop distribution.

Cherry Studio is developed by CherryHQ and its contributors. Original authorship and history are retained. This fork is unofficial. / 原版由 CherryHQ 及其贡献者开发，本项目保留原作者署名与历史，不代表官方。[AGPL-3.0](../LICENSE) · [上游说明 / Upstream README](../README.md)
