## 触手怪 BIT（BrainTentacle）

触手怪 BIT 是一个开源（Apache-2.0）的桌面 AI Agent：Electron 托盘壳 + Rust 核心（bit-core）+ React 前端。你可以配置任意 AI 提供方流式对话，让 AI 调用本机工具、自写脚本、沉淀记忆与技能；密钥等敏感信息对 AI 脱敏，全部数据保存在本机。

## 核心特性

- 流式对话：Markdown 渲染、多模态图片、文档与链接解析、上下文与缓存命中统计
- 工具中枢：内置工具开关、本机解释器自动探测、AI 自写脚本即刻成为工具
- MCP 双向：接入任意 MCP 服务器，自身也暴露标准 MCP 端点供其他客户端调用
- 记忆与技能：AI 在对话中自行沉淀（add_memory / skill），跨会话复用
- 安全防护：HiddenCode 脱敏、L2 PASS 二级审核、全量审计日志
- 远程访问：OpenAI 兼容端点 + 双重认证 + 手机 App 扫码连接
- 系统托盘：右键任务面板、悬浮预览、状态指示灯，后台常驻不丢任务
- 全平台自动更新：Windows / macOS / Linux 安装包由 tag 触发 CI 构建

## 快速开始

1. 安装：到 [Releases](https://github.com/yxpil/BrainTentacle/releases) 下载对应平台安装包，或用包管理器安装，详见 [[安装与更新]]。
2. 填写 AI Provider：进入「AI 设置」页，添加提供方（协议 / Base URL / API Key / 模型，可点「从 API 获取」拉取模型列表），点击播放按钮激活。
3. 开始对话：回到「对话」页发送消息；工具调用过程会以卡片展示，审批模式可在「每次询问 / 自动审批 / 完全放行」间切换。

## 目录

- [[安装与更新]]：各平台安装渠道与版本发布节奏
- [[功能总览]]：十个页面与系统托盘功能速览
- [[安全与脱敏]]：HiddenCode、L2 PASS、审计日志
- [[工具与-MCP]]：自定义工具、MCP 扩展、WorkWith 本地服务
- [[开发与构建]]：本地运行、测试与发版流程
- [[FAQ]]：常见问题

## 相关链接

- 仓库：[yxpil/BrainTentacle](https://github.com/yxpil/BrainTentacle)
- 发布页：[Releases](https://github.com/yxpil/BrainTentacle/releases)
- 许可：Apache License 2.0，永久免费，无内购、无订阅、无遥测
