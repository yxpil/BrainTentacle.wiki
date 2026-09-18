## 触手怪 BIT（BrainTentacle）

触手怪 BIT 是一个开源（Apache-2.0）的桌面 AI Agent：**Electron 托盘壳 + Rust 核心（bit-core）+ React 前端**，同一份核心也构建 Tauri 2 原生壳。你可以配置任意 AI 提供方流式对话，让 AI 调用本机工具、自写脚本、沉淀记忆与技能；密钥等敏感信息对 AI 脱敏，全部数据保存在本机。

**永久免费**：无内购、无订阅、无功能锁、无遥测，可随时自行编译。

[下载安装](https://github.com/yxpil/BrainTentacle/releases) · [官网](https://osbt.space) · [QQ 交流群](https://qm.qq.com/q/qlFr8ct0ps) · [问题反馈](https://github.com/yxpil/BrainTentacle/issues)

## 核心特性

- **对话**：流式输出、Markdown 渲染、多模态图片、文档与链接解析、上下文压缩与缓存命中统计
- **工具中枢**：内置工具开关、本机解释器自动探测、AI 写一段脚本即刻成为工具
- **三层扩展**：本地插件（`plugin.json` 声明工具 / 提示词 / 技能 / 定时任务）、MCP 扩展（接入任意 MCP 服务器）、WorkWith（托管本地服务并自动接入 MCP，**添加即可自动扫描运行**）
- **MCP 双向**：既能接入外部 MCP 服务器，自身也暴露标准 MCP 端点供其他客户端调用
- **记忆与技能**：AI 在对话中自行沉淀（`add_memory` / `skill`），跨会话复用
- **安全防护**：HiddenCode 脱敏、L2 PASS 二级审核、全量审计日志
- **远程访问**：OpenAI 兼容端点 + 双重认证 + 手机 App 扫码连接
- **系统托盘**：右键任务面板、悬浮预览、状态指示灯，后台常驻不丢任务
- **全平台**：Windows / macOS / Linux（含龙芯 LoongArch64 与 RISC-V 的 CLI 形态），tag 触发 CI 出包并自动更新

## 快速开始

1. **安装**：到 [Releases](https://github.com/yxpil/BrainTentacle/releases) 下载对应平台安装包，或用包管理器安装，详见 [[安装与更新]]。
2. **配模型**：进入「AI 设置」页 → 添加提供方（协议 / Base URL / API Key / 模型，可点「从 API 获取」拉取模型列表）→ 点播放按钮激活。
3. **开始对话**：回到「对话」页发送消息；工具调用过程以卡片展示，审批模式可在「每次询问 / 自动审批 / 完全放行」间切换。

> 想看**每一步要看到什么、卡住了怎么办**？走一遍 [[快速上手]]。
> 已经装好了，只想**加能力**？直接看 [[扩展与插件]]。

## 文档目录

**入门**

- [[快速上手]] —— 从安装到跑通第一件事的完整教程（含常见卡点速查）
- [[安装与更新]] —— 各平台安装渠道、疑难放行、自动更新与版本发布节奏
- [[功能总览]] —— 十个页面与系统托盘功能速览
- [[FAQ]] —— 常见问题

**扩展**

- [[扩展与插件]] —— 三层扩展体系：本地插件（`plugin.json` 详解）/ MCP 扩展 / WorkWith 本地服务托管
- [[工具与-MCP]] —— 工具注册与启停、解释器探测、写脚本变工具、MCP 双向集成

**安全**

- [[安全与脱敏]] —— HiddenCode、L2 PASS、审计日志

**参与**

- [[开发与构建]] —— 本地运行、测试与发版流程
- [[友情链接]] —— 同门项目、工具集仓库与生态资源

## 友情链接（简版）

- **[TentacleTool](https://github.com/yxpil/TentacleTool)** —— 触手怪的 MCP 工具集：13 个零依赖 MCP 服务器，扫描端口即可接入
- **[bit](https://github.com/yxpil/bit)** —— 同一 Rust 核心的 Tauri 2 原生壳（龙芯 / RISC-V 的 GUI 首选）
- **[bit-mobile](https://github.com/yxpil/bit-mobile)** —— 安卓伴侣端：扫码配对，随身对话与工具审批
- **[Model Context Protocol](https://modelcontextprotocol.io)** —— BIT 的 MCP 实现所遵循的开放协议
- **[awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)** —— 社区 MCP 服务器合集，找扩展的地方

> 完整名单（含 PANOPTES / SECFORGE / Neton / Firelin / BITSDK 等）见 [[友情链接]]。欢迎提 Issue 或 PR 投稿。

## 相关链接

- 仓库：[yxpil/BrainTentacle](https://github.com/yxpil/BrainTentacle)
- 发布页：[Releases](https://github.com/yxpil/BrainTentacle/releases)
- 官网：[osbt.space](https://osbt.space)
- 许可：Apache License 2.0，永久免费，无内购、无订阅、无遥测
