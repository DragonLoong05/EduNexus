<div align="center">

# 知枢 EduNexus：校园智能知识库 Agent 系统

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

*Campus Knowledge Agent Platform · V1 二次开发版本*

</div>

## 项目简介

知枢 EduNexus 是一个面向高校场景的校园智能知识库 Agent 系统，服务学生、教师和校园管理人员。系统围绕校园文档、课程资料、规章制度、奖学金政策、保研政策和办事流程等资料，提供知识库构建与智能问答能力，帮助学生和教职工快速获取准确的校园信息。

> **本项目基于开源 [Yuxi](https://github.com/xerrors/Yuxi) 框架进行二次开发**，复用了其 RAG、知识图谱、Agent 编排、文档解析和工具调用等核心能力，并在此基础上面向高校场景进行了品牌、前端展示、Agent 模板和上传体验等方面的定制化改造。

## V1 已完成内容

EduNexus V1 在 Yuxi v0.6.0 基础上完成了以下改造：

### 品牌与前端改造

- **项目品牌重构**：从"语析 Yuxi"全面改造为"知枢 EduNexus：校园智能知识库 Agent 系统"
- **浏览器标题、favicon、侧边栏 Logo**：已替换为 EduNexus 品牌标识
- **首页改造**：重构为校园智能知识库 Agent 系统展示页，替换了原 Yuxi 开源平台文案和 GitHub Stars 展示
- **旧品牌清理**：清理了首页 GitHub Stars 入口、设置弹窗 Yuxi Star 卡片、登录页旧项目链接等前端可见的旧品牌残留
- **默认 AI 身份**：AI 助手默认身份从"语析"改为"知枢 EduNexus"

### 校园 Agent 模板

- 在新建 Agent 配置流程中接入了 **7 个通用高校 Agent 模板**
- 选择模板后自动预填对应的系统提示词（system prompt）
- 所有校园政策类模板均包含知识库优先、不编造政策、资料不足时提示咨询官方等安全约束

### 文件上传体验优化

- 文件上传弹窗中替换了旧的 Yuxi 文档外链，改为本地可展开的文档解析提示面板
- 面板包含支持的文档格式说明、格式转换建议、OCR 提醒和第三方工具隐私提醒
- 提供可选的 PDF 格式转换工具入口（含第三方免责声明）

### 示例验证

- 已完成**奖学金助手 + 奖学金政策演示知识库**的小型验证闭环
- 上传"奖学金评定办法"演示文档后，知识库检索可命中申请材料和评定流程
- 奖学金助手可基于知识库回答，对文档未覆盖的信息（如奖学金金额）能够提示资料不足而不编造

## 核心能力

### 复用 Yuxi 的底层能力

- **RAG 检索增强生成**：多格式文档上传，支持 Embedding / Rerank 配置及知识库评估
- **知识图谱**：基于 LightRAG 的图谱构建与可视化，支持属性图谱并参与智能体推理
- **Agent 编排**：基于 LangGraph v1，支持子智能体、Skills、MCP、工具调用与中间件机制
- **文档解析**：支持 PDF、Word、Markdown、图片等多种格式的智能解析与分块
- **平台工程化**：Vue 3 + FastAPI 架构，Docker Compose 一键部署，支持暗黑模式

### EduNexus V1 的场景化改造

- **校园场景首页**：面向高校用户的品牌展示和入口设计
- **校园 Agent 模板**：7 个预置模板，覆盖校园问答、保研、奖学金、课程复习、规章制度、办事流程
- **知识库问答安全约束**：校园政策类问题优先基于知识库回答，不编造政策
- **文件上传体验优化**：本地化文档解析提示，隐私提醒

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

## 校园 Agent 模板

| 模板名称 | 适用场景 |
|---|---|
| 校园问答助手 | 校园生活、通知查询、学习咨询、综合问答 |
| 保研政策助手 | 推免政策、成绩排名、科研竞赛加分、材料准备、时间线整理 |
| 奖学金助手 | 评定办法、申请条件、材料清单、评定流程 |
| 课程复习助手 | 课程资料总结、复习提纲、模拟问答、易错点提示 |
| 规章制度助手 | 学生手册、学籍管理、宿舍管理、请假、处分 |
| 办事流程助手 | 证明开具、竞赛报名、报销、请假、材料提交 |

> 空白模板保留原始默认配置，不预填校园专用提示词，用户可自由定义 Agent 行为。

## 典型使用流程

1. **创建或进入知识库**：在"知识库"页面创建新知识库，或选择已有知识库
2. **上传校园文档**：上传校园政策文件、课程资料、规章制度等文档（支持 PDF、DOCX、Markdown 等格式）
3. **等待解析入库**：系统自动解析文档内容并建立索引
4. **新建 Agent 配置**：在 Agent 页面新建配置，选择对应的校园 Agent 模板（如"奖学金助手"）
5. **关联知识库**：在 Agent 配置中关联已上传的知识库
6. **开始问答**：在对话中询问校园相关问题，Agent 将基于知识库资料回答

## 示例验证

当前已完成的奖学金助手验证示例：

1. 上传一份"奖学金评定办法"演示文档（见 `saves/knowledge_base_data/`）
2. 知识库解析后，检索可命中奖学金申请条件、材料要求和评定流程
3. 使用"奖学金助手"模板创建 Agent 配置，关联该知识库
4. 提问"如何申请奖学金"，助手基于知识库列出申请条件和材料清单
5. 提问"奖学金金额是多少"，若文档未包含该信息，助手提示"当前知识库资料不足，建议咨询辅导员或学生工作部门"

## 快速开始

### 环境要求

- Docker 及 Docker Compose
- 8GB 以上可用内存（推荐 16GB）

### 启动步骤

```bash
# 1. 获取项目代码后进入项目根目录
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

# 或后台运行
docker compose up -d --build

# 5. 访问系统
# 前端页面：http://localhost:5173
# 后端 API：http://localhost:5050

# 6. 停止项目
docker compose stop
```

首次启动后，访问 `http://localhost:5173` 进入系统首页。首次运行时需要创建超级管理员账户，然后登录系统进行模型供应商配置、知识库创建和 Agent 配置。

## 项目截图

> 后续将补充 EduNexus 的首页展示、校园 Agent 模板选择、文件上传解析提示、知识库检索测试和 Agent 基于知识库问答等截图。

## 后续开发方向

- **校园 Agent 模板管理升级**：将模板从前端常量升级为后端配置或数据库管理，支持动态增删改
- **校园示例知识库数据集**：增加更多校园场景的演示文档（含免责声明）
- **知识库自动绑定**：优化 Agent 与知识库的关联体验，减少每次手动 @ 知识库
- **文件解析能力增强**：优化复杂排版文档的解析效果，增加解析失败时的明确反馈
- **回答可追溯展示**：增加基于引用来源的回答溯源展示，让用户看到每条回答的依据
- **EduNexus 文档站改造**：将 VitePress 文档站从 Yuxi 改造为 EduNexus 使用手册
- **更多校园场景**：就业助手、竞赛助手、实验室安全助手、论文助手等

## 致谢与开源声明

### 关于 Yuxi

本项目基于开源 [Yuxi](https://github.com/xerrors/Yuxi) 框架进行二次开发，复用了其 RAG、知识图谱、Agent 编排、文档解析和工具调用等核心能力，并在此基础上面向高校场景进行了品牌、前端展示、Agent 模板和上传体验等方面的定制化改造。

Yuxi 原项目采用 MIT 许可证开源，在此对 Yuxi 项目的作者和贡献者表示诚挚感谢。

### 上游项目致谢

本项目（及 Yuxi 原项目）参考并引用了以下优秀开源项目：

- [LightRAG](https://github.com/HKUDS/LightRAG) — 图谱构建与检索的基础包
- [DeepAgents](https://github.com/IDEA-CCNL/DeepAgents) — 深度智能体框架
- [DeerFlow](https://github.com/bytedance/deer-flow) — 参考了其 Sandbox 智能体架构的实现思路
- [RAGflow](https://github.com/infiniflow/ragflow) — 参考了其文档 Text Chunking 的分块策略
- [LangGraph](https://github.com/langchain-ai/langgraph) — 多智能体编排框架，核心架构基础

## 许可证

本项目采用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

---

<div align="center">

**知枢 EduNexus — 让校园知识触手可及**

</div>
