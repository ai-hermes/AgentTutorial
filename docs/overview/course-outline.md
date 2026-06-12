# Agent 课程总纲（重构版）

## 课程目标

围绕 `Pi Agent` 构建一套从“技术实现”到“业务增长”的完整课程体系，最终支撑毕业项目：`RethinkAI 增长 Agent`。

## 模块 1：Pi Agent 基础

### Lesson 01：Pi Agent 入门与工程初始化
- 认知：什么是 Agent，和传统应用/工作流的区别
- 实操：项目结构、环境、配置、最小可运行 Agent
- 产出：`lesson01` 可运行 Demo

### Lesson 02：工具调用与任务执行闭环
- 认知：Tool Use、函数调用、权限边界
- 实操：把一个真实任务拆成“计划-执行-验证”
- 产出：一个可重复执行的任务 Agent

## 模块 2：Context Engineering（上下文工程）

### Lesson 03：上下文设计基础（问题拆解）
- 内容：上下文窗口、信息分层、指令优先级
- 实操：为同一任务设计短/中/长三种上下文版本
- 产出：上下文设计检查清单

### Lesson 04：上下文修复与优化（参考 how_to_fix_your_context）
- 内容：上下文污染、冲突指令、召回噪声
- 实操：基于常见失败样例做修复实验
- 产出：上下文 Debug 模板与修复流程

## 模块 3：Pi Coding Agent

### Lesson 05：Coding Agent 开发工作流
- 内容：读代码、改代码、跑测试、回归验证
- 实操：实现一个端到端编码任务
- 产出：可复用的 Coding Agent SOP

### Lesson 06：代码质量与安全约束
- 内容：lint/test/checklist、回滚策略、风险控制
- 实操：为 Coding Agent 增加质量闸门
- 产出：质量基线配置

## 模块 4：Pi Dynamic Workflow

### Lesson 07：动态工作流建模
- 内容：状态机、分支、重试、人工介入点
- 实操：从线性流程升级为动态编排
- 产出：动态工作流定义文件

### Lesson 08：失败恢复与长任务编排
- 内容：幂等、断点续跑、任务补偿
- 实操：构建“可恢复”的多步骤任务
- 产出：故障注入与恢复演示

## 模块 5：从短程到长程 Agent

### Lesson 09：短程 Agent 到长程 Agent 的架构演进
- 内容：短程任务、长程目标、记忆层、计划层、执行层
- 实操：把“单轮任务 Agent”升级为“多轮持续执行 Agent”
- 产出：短程/长程 Agent 对比实现与选型清单

## 模块 6：知识库与 RAG

### Lesson 10：知识库接入与问答增强
- 内容：文档切分、索引、检索、答案约束
- 实操：把业务知识接入 Agent
- 产出：RAG 版问答 Agent

## 模块 7：Multi-Agent 协作系统

### Lesson 11：多 Agent 分工与协同
- 内容：Planner/Executor/Reviewer 角色设计
- 实操：构建 3 角色协作链路
- 产出：一个可观测的多 Agent Demo

## 模块 8：MCP 与 Skill 体系

### Lesson 12：MCP 基础与 Skill 设计
- 内容：MCP 协议角色、工具发现、Skill 封装边界
- 实操：把一个业务能力封装成可复用 Skill
- 产出：MCP Skill MVP（含调用示例与约束）

## 模块 9：多模态 Agent 能力

### Lesson 13：多模态输入与理解（文本/图像/音频）
- 内容：多模态任务拆解、输入标准化、跨模态对齐
- 实操：实现“文+图+音”统一理解的 Agent 管道
- 产出：多模态输入适配层与样例数据集

### Lesson 14：多模态输出与交互编排
- 内容：多模态响应设计、结构化输出、延迟与成本权衡
- 实操：生成图文摘要/语音播报/可视化报告
- 产出：多模态响应模板与体验规范

## 模块 10：微信生态集成

### Lesson 15：微信协议接入（weixin-bot-api）
- 内容：消息收发协议、事件处理、安全与限流
- 实操：把 Agent 能力接入微信 Bot 通道
- 产出：微信 Bot MVP
- 参考：
  - <https://github.com/hao-ji-xing/openclaw-weixin/blob/main/weixin-bot-api.md>

### Lesson 16：微信小程序 AI 能力集成
- 内容：小程序 AI 接口能力边界、会话体验设计
- 实操：将 Agent 服务封装为小程序端可调用能力
- 产出：小程序 AI 交互 Demo
- 参考：
  - <https://developers.weixin.qq.com/miniprogram/dev/ai/guide.html>

## 模块 11：观测与评估（Langfuse）

### Lesson 17：Agent 可观测性与评估体系
- 内容：Trace、Prompt 版本、成本、质量评估
- 实操：接入 Langfuse，建立“观测-评估-优化”闭环
- 产出：课程统一观测面板与评估报告模板

## 模块 12：毕业项目（RethinkAI 增长实战）

### Capstone：RethinkAI Growth Agent

项目背景：
- 产品：面向企业的聊天记录分析工具（RethinkAI）

业务目标：
1. 建立个人 IP
2. 吸引目标用户并完成私域运营
3. 推广 RethinkAI 应用并找到目标受众

项目拆解：
- 阶段 A：用户画像与场景定义（谁会买、为何买）
- 阶段 B：内容生产 Agent（选题、脚本、分发）
- 阶段 C：线索运营 Agent（评论/私信/表单/社群）
- 阶段 D：销售支持 Agent（案例整理、异议处理、跟进提醒）
- 阶段 E：增长仪表盘（内容、线索、转化全链路指标）

最终交付：
- 一套可运行的增长 Agent 系统
- 一份可复盘的 30 天增长报告
- 一个可对外展示的个人 IP + 产品案例
