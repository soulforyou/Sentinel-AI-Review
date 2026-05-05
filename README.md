\# 🛡️ Sentinel-AI: 基于 Azure OpenAI 的多智能体自动化代码审查系统



!\[License](https://img.shields.io/badge/license-MIT-blue.svg)

!\[Python](https://img.shields.io/badge/python-3.9%2B-blue)

!\[Azure](https://img.shields.io/badge/Azure-OpenAI-0089D6?logo=microsoft-azure)

!\[Agent](https://img.shields.io/badge/Architecture-Multi--Agent-success)



\## 📖 项目简介 (Overview)



Sentinel-AI 是一个专为研发团队构建的自动化代码审查 (Code Review) 工作流。针对传统人工 Review 耗时长、易疲劳漏判边界条件（Edge Cases）等痛点，本项目利用 \*\*多智能体协作 (Multi-Agent Collaboration)\*\* 与 \*\*长链推理 (Long-Chain Reasoning)\*\* 技术，在 Pull Request (PR) 阶段提供准实时的深度代码审计。



本项目底层接入 \*\*Azure OpenAI Service\*\*，确保了企业核心代码资产的绝对隐私与数据合规（0 数据用于模型训练）。



\## ✨ 核心特性 (Key Features)



\*   🔒 \*\*企业级隐私保障:\*\* 完全基于 Azure OpenAI 部署，代码数据不泄露、不留存。

\*   🤖 \*\*多 Agent 协作路由:\*\* 细分「上下文检索」、「规范审查」、「深度逻辑推理」与「总结反馈」角色，各司其职，降低模型幻觉。

\*   🧠 \*\*深度长链推理 (CoT):\*\* 突破传统的静态代码扫描 (Lint)，Agent 能够动态追踪变量生命周期，通过自我反思 (Self-Reflection) 主动寻找并发竞态条件、空指针等深层逻辑漏洞。

\*   ⚡ \*\*CI/CD 无缝集成:\*\* 通过 Webhook 完美融入 GitHub Actions / Azure DevOps 等标准开发流水线。



\## 🏗️ 系统架构 (Architecture)

```mermaid

graph TD

&#x20;   A\[开发者提交 Pull Request] -->|Webhook 触发| B(触发与上下文 Agent)

&#x20;   B -->|检索关联 Issue / 架构文档| C{路由分发}

&#x20;   

&#x20;   C --> D\[规范与安全审查 Agent]

&#x20;   C --> E\[深度逻辑审查 Agent<br/>长链推理引擎]

&#x20;   

&#x20;   D -->|发现基础规范/秘钥硬编码| F(总结与反馈 Agent)

&#x20;   E -->|发现潜在逻辑漏洞/边界异常| F

&#x20;   

&#x20;   F -->|生成结构化 Markdown 报告| G\[自动在 PR 中添加 Review Comments]

# soulforyou
