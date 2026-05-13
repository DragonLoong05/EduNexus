<div align="center">

# 知枢 EduNexus：校园智能知识库 Agent 系统

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

*Campus Knowledge Agent Platform*

</div>

## 项目简介

知枢 EduNexus 是一个面向高校场景的校园智能知识库 Agent 系统，连接校园文档、课程资料、规章制度、教务通知与办事流程，为学生、教师和管理人员提供可追溯、可配置、可扩展的智能问答与办事引导服务。

> **本项目基于开源 [Yuxi](https://github.com/xerrors/Yuxi) 框架进行二次开发**，保留了 Yuxi 的 RAG、知识图谱、Agent 编排、工具调用、文档解析等核心能力，面向高校场景进行了品牌、场景定位、Agent 模板设计、示例数据和文档层面的定制化改造。

## 项目背景

高校校园中存在大量分散的文档与信息来源：课程资料、规章制度、教务通知、办事流程说明、科研文献等。学生、教师和管理人员在这些信息之间反复查找、比对，效率低下且容易遗漏关键信息。

知枢 EduNexus 致力于将 AI Agent、检索增强生成（RAG）与知识图谱技术引入校园场景，构建一个统一的校园知识服务入口，降低信息获取门槛，提升校园信息服务体验。

## 当前二次开发内容

本项目在 Yuxi v0.6.0 基础上已完成以下品牌与场景化改造：

- **项目品牌**：从"语析 Yuxi"改造为"知枢 EduNexus：校园智能知识库 Agent 系统"
- **浏览器标题、favicon 与侧边栏 Logo**：已替换为 EduNexus 品牌标识
- **首页定位**：改造为校园智能知识库 Agent 系统首页，替换了原 Yuxi 开源平台文案
- **前端旧品牌清理**：已移除首页 GitHub Stars 展示、Yuxi 项目文档入口、设置弹窗 Yuxi Star 卡片、登录页旧项目链接等
- **默认 AI 身份**：AI 助手默认身份已从"语析"改为"知枢 EduNexus"

## 核心能力

EduNexus 继承了 Yuxi 的完整技术栈，具备以下核心能力：

- **智能体开发**：基于 LangGraph v1，支持子智能体、Skills、MCP、工具调用与中间件机制
- **知识库（RAG）**：多格式文档上传，支持 Embedding / Rerank 配置及知识库评估
- **知识图谱**：基于 LightRAG 的图谱构建与可视化，支持属性图谱并参与智能体推理
- **文档解析**：支持 PDF、Word、Markdown、图片等多种格式的智能解析与分块
- **平台工程化**：Vue 3 + FastAPI 架构，支持暗黑模式、Docker 一键部署与生产级运维

## 校园应用场景

知枢 EduNexus 拟围绕以下校园场景提供智能 Agent 服务：

| 场景 | 说明 |
|---|---|
| 校园问答助手 | 综合校园信息问答，覆盖学习、生活、管理等多方面 |
| 教务通知助手 | 教务通知解读与查询，帮助师生快速获取关键信息 |
| 课程资料助手 | 课程资料问答，辅助学生理解课程内容和完成作业 |
| 规章制度助手 | 学校规章制度问答，帮助快速查找相关政策规定 |
| 科研资料助手 | 科研文献与资料问答，辅助研究工作开展 |
| 办事流程助手 | 办事流程引导，围绕请假、证明、竞赛报名、奖学金等提供步骤化指引 |

> 以上场景为当前设计方向。部分 Agent 模板仍在规划开发中，具体实现进度参见项目后续更新。

## 技术架构

| 层级 | 技术选型 |
|---|---|
| 前端框架 | Vue 3 + Vite + Ant Design Vue |
| 状态管理 | Pinia |
| 后端框架 | FastAPI (Python 3.12+) |
| Agent 编排 | LangGraph v1 |
| 知识图谱 | LightRAG + Neo4j + Graphology / Sigma.js |
| 向量数据库 | Milvus |
| 关系数据库 | PostgreSQL |
| 缓存 / 任务队列 | Redis |
| 对象存储 | MinIO |
| 部署方式 | Docker Compose |

## 快速开始

### 环境要求

- Docker 及 Docker Compose
- 8GB 以上可用内存（推荐 16GB）

### 启动步骤

```bash
# 1. 获取项目代码后进入项目目录
cd Yuxi

# 2. 执行初始化脚本
# Linux / macOS
./scripts/init.sh

# Windows PowerShell
.\scripts\init.ps1

# 3. 配置环境变量
# 复制 .env.template 为 .env，填写必要的 API Key
# 至少需要配置一个模型供应商的 API Key（如 SILICONFLOW_API_KEY）

# 4. 启动所有服务
docker compose up --build

# 5. 访问系统
# 前端页面：http://localhost:5173
# 后端 API：http://localhost:5050
```

首次启动后，访问 `http://localhost:5173` 进入系统首页。首次运行时需要创建超级管理员账户，然后登录系统进行模型供应商配置、知识库创建和 Agent 配置。

## 使用流程

1. **配置模型供应商**：在"设置 → 模型配置"中添加至少一个可用的模型供应商
2. **创建知识库**：在"知识库"页面创建知识库并上传校园文档（课程资料、规章制度、通知公告等）
3. **配置 Agent**：在"智能体"页面创建或配置校园 Agent，关联知识库和工具
4. **开始对话**：在 Agent 对话页面进行校园知识问答和办事流程咨询
5. **知识图谱**（可选）：构建校园知识图谱，增强智能体推理能力

## 项目截图

> 后续将补充知枢 EduNexus 的首页、登录页、知识库问答页、校园 Agent 配置页截图。

## 后续规划

- 完善 6 类校园 Agent 模板的 Prompt 和内置配置
- 添加校园示例知识库文档（含免责声明）
- 改造 VitePress 文档站为 EduNexus 使用手册
- 校园场景知识库评估基准建设
- 校园问答安全与合规约束的进一步完善

## 致谢与开源声明

### 关于 Yuxi

本项目基于开源 [Yuxi](https://github.com/xerrors/Yuxi) 框架进行二次开发，面向高校场景进行了品牌、场景、Agent 模板、示例数据和文档层面的定制化改造。

Yuxi 原项目采用 MIT 许可证开源，在此对 Yuxi 项目的作者和贡献者表示诚挚感谢。没有 Yuxi 提供的优秀技术架构和工程基础，知枢 EduNexus 的开发将需要从零开始。

### 上游项目致谢

本项目（及 Yuxi 原项目）参考并引用了以下优秀开源项目：

- [LightRAG](https://github.com/HKUDS/LightRAG) — 图谱构建与检索的基础包
- [DeepAgents](https://github.com/IDEA-CCNL/DeepAgents) — 深度智能体框架
- [DeerFlow](https://github.com/bytedance/deer-flow) — 参考了其 Sandbox 智能体架构的实现思路
- [RAGflow](https://github.com/infiniflow/ragflow) — 参考了其文档 Text Chunking 的分块策略
- [LangGraph](https://github.com/langchain-ai/langgraph) — 多智能体编排框架，本项目的核心架构基础

在此向上游项目致以诚挚的感谢。

## 许可证

本项目采用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

---

<div align="center">

**知枢 EduNexus — 让校园知识触手可及**

</div>
