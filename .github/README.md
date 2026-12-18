<p align="center"><a href="https://github.com/TUR1412"><img src="https://github.com/TUR1412.png?size=128" width="72" height="72" alt="TUR1412"></a></p>
<h1 align="center">CherryProMax</h1>
<p align="center"><strong>让请求有始有终。</strong><br>Cherry Studio · Independent desktop edition</p>
<p align="center">增强版作者与维护者 <a href="https://github.com/TUR1412">TUR1412</a> · <a href="https://github.com/TUR1412/CherryProMax/compare/main...pro-max">分支差异</a> · <a href="https://github.com/CherryHQ/cherry-studio">上游项目</a></p>

## 从源码开始，而不是从安装包开始

**`pro-max` 是 CherryProMax 的长期产品分支。** 目标是直接从这棵源码树构建增强版客户端，不要求用户先安装原版再打补丁。新增功能和修复在这里开发、测试和维护。`main` 保留上游对照，更新由维护者按需选择，不自动合并到产品分支。

> **开发中，尚未发布独立安装包。** 本分支以 [Cherry Studio `5b573a23`](https://github.com/CherryHQ/cherry-studio/commit/5b573a235dc05bee7df1015073331c403f454531) 为起点。`package.json` 的版本字段来自上游，不是 CherryProMax 的发行版本。当前打包配置仍需完成应用标识、用户数据、协议注册及更新通道隔离。请勿用开发构建覆盖正式安装。

## 本分支做了什么

| 发生了什么 | 这份源码中的处理 |
| :--- | :--- |
| 选好备用密钥后，它被停用、替换或删除 | 懒加载期间及激活前复核。跳过不再可用的候选项，按原顺序寻找下一把，不切换到无法核实的路由。 |
| 服务端规定了等待时间 | 对可重试的请求，遵守 `Retry-After` 和 `Retry-After-Ms` 的较长值。明确禁止重试时，不再切换凭据、修复参数或改用其他模型。 |
| 失败信息带有请求片段 | 重试原因只使用 HTTP 状态码或固定分类。重试模块不把原始错误消息复制到状态卡片和失败摘要，调用方仍收到原始异常。 |

[重试源码](../src/main/ai/runtime/aiSdk/retry/) · [测试用例](../src/main/ai/runtime/aiSdk/retry/__tests__/) · [行为边界](../docs/dev/references/ai/model-retry.md) · [开发环境](../docs/dev/contrib/development.md)

## 与 CherryPlus 的区别

[CherryPlus](https://github.com/TUR1412/CherryPlus) 是 TUR1412 单独维护的 Windows 补丁项目。[3.5.1 的发布记录](https://github.com/TUR1412/CherryPlus/commit/21cf72314c9e35734fed4008ffc6e7b82e4af11ef67b0583ff40823a7151c02f) 可核对其实现。持续重试、PVP 快速恢复、断流草稿、智能体续接、批量密钥与端点管理，均需在这个分支分别移植和验证。补丁的测试结果不等于完整版已通过验收。

## English

**CherryProMax is the independent desktop source edition maintained by [TUR1412](https://github.com/TUR1412).** `pro-max` is the long-lived product branch, not an automatically refreshed mirror. `main` is an upstream reference. Upstream contributions are prepared separately so that branding and distribution changes do not become part of a feature review.

This development snapshot revalidates replacement credentials, respects explicit retry directives and limits error details in retry status and logs. A standalone installer is not available yet. [CherryPlus](https://github.com/TUR1412/CherryPlus) is a separate Windows patch, not a build of this branch.

Cherry Studio is developed by CherryHQ and its contributors. Original authorship and history are retained. This fork is unofficial. / 原版由 CherryHQ 及其贡献者开发，本项目保留原作者署名与历史，不代表官方。[AGPL-3.0](../LICENSE) · [上游说明 / Upstream README](../README.md)
