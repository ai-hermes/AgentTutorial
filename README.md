# AgentTutorial

> 把 Agent 落地到真实业务，而不是停留在 Demo。

很多人学完 Agent 教程后的状态是：跑通了 Hello World，但不知道怎么用它解决一个真实问题。这套课程的不同之处在于——**全程围绕一个真实产品做实战**：每一节课的产出，都会成为这个产品工程与增长链路上的一块积木。

## 这套课程适合谁

- 想把 Agent 用在真实业务里的开发者
- 想理解 Agent 能力边界、做出正确技术选型的产品经理
- 想用 Agent 提升内容与运营效率的运营同学

不适合：只想了解大模型原理、不打算动手的读者。

## 课程主线

一条贯穿始终的路径：**单 Agent → 多 Agent → 可观测 → 可运营**。

| # | 模块 | 你会学到 |
|---|------|----------|
| 1 | [Pi Agent 基础](./modules/01-pi-agent-foundations/) | 最小可运行 Agent、工具调用闭环 |
| 2 | [Context Engineering](./modules/02-context-engineering/) | 上下文设计、调试与修复 |
| 3 | [Pi Coding Agent](./modules/03-pi-coding-agent/) | 编码工作流、质量与安全闸门 |
| 4 | [Pi Dynamic Workflow](./modules/04-pi-dynamic-workflow/) | 动态编排、失败恢复 |
| 5 | [短程到长程 Agent](./modules/05-short-to-long-running-agent/) | 记忆层、计划层、持续执行 |
| 6 | [知识库与 RAG](./modules/06-knowledge-base-and-rag/) | 业务知识接入与问答增强 |
| 7 | [Multi-Agent 协作](./modules/07-multi-agent-systems/) | Planner/Executor/Reviewer 协同 |
| 8 | [MCP 与 Skill 体系](./modules/08-mcp-and-skill/) | 能力封装与复用 |
| 9 | [多模态 Agent](./modules/09-multimodal-agent/) | 文/图/音输入理解与输出编排 |
| 10 | [微信生态集成](./modules/10-wechat-ecosystem/) | Bot 协议接入、小程序 AI |
| 11 | [观测与评估](./modules/11-observability-and-evaluation/) | Langfuse 观测-评估-优化闭环 |
| 12 | [毕业项目：Growth Agent](./modules/12-capstone-rethinkai-growth/) | 用 Agent 给真实产品做增长 |

## 贯穿全课的实战案例

课程所有实操都基于同一个真实产品展开：[RethinkAI](#)（一款面向企业的聊天记录分析工具）。选择真实产品而非玩具案例，是因为只有真实场景才会暴露真实问题——脏数据、模糊需求、成本约束、效果衡量。

你完全可以把课程中的方法平移到自己的产品上：每节课的产出都设计为可替换业务对象的通用模板。

## 学习产出

完成课程后，你将获得：

- 一套可复用的 Agent 工程骨架
- 一条从需求到上线的 Agent 交付流程
- 一套基于 Langfuse 的观测与评估闭环
- 一个完整的"用 Agent 做产品增长"实战复盘（毕业项目）

## 快速开始

1. 阅读 [课程总纲](./docs/overview/course-outline.md)，了解整体路径
2. 从 [Lesson 01](./lessons/01-pi-agent-bootstrap/) 开始动手
3. 跟随 [Roadmap](./docs/planning/roadmap.md) 查看内容更新进度

## 仓库结构

```text
.
├── docs/        # 总纲、路线图、毕业项目说明
├── modules/     # 12 个模块的目标与验收标准
├── lessons/     # 每节课的正文、代码与作业
└── templates/   # 教程写作模板
```

## 交流与反馈

- 课程持续更新中，Star/Watch 本仓库获取更新通知
- 对课程内容有疑问或建议，欢迎提 [Issue](../../issues)
- 想和作者交流 Agent 落地实践，见各课结尾的联系方式

## License

本课程内容采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh) 许可，代码部分采用 MIT 许可。
