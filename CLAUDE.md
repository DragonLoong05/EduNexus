
# 项目目录结构 (Project Overview)

Yuxi 是一个基于大模型的智能知识库与知识图谱智能体开发平台，融合了 RAG 技术与知识图谱技术，基于 LangGraph v1 + Vue.js + FastAPI + LightRAG 架构构建。项目完全通过 Docker Compose 进行管理，支持热重载开发。

## 开发准则

Avoid over-engineering. Only make changes that are directly requested or clearly necessary. Keep solutions simple and focused.

Don't add features, refactor code, or make "improvements" beyond what was asked. A bug fix doesn't need surrounding code cleaned up. A simple feature doesn't need extra configurability.

Don't add error handling, fallbacks, or validation for scenarios that can't happen. Trust internal code and framework guarantees. Only validate at system boundaries (user input, external APIs). Don't use backwards-compatibility shims when you can just change the code.

Don't create helpers, utilities, or abstractions for one-time operations. Don't design for hypothetical future requirements. The right amount of complexity is the minimum needed for the current task. Reuse existing abstractions where possible and follow the DRY principle.

## 开发与调试工作流 (Development & Debugging Workflow)

本项目完全通过 Docker Compose 进行管理。所有开发和调试都应在运行的容器环境中进行。使用 `docker compose up -d` 命令进行构建和启动。

**核心原则**:

1. 由于 api-dev 和 web-dev 服务均配置了热重载 (hot-reloading)，本地修改代码后无需重启容器，服务会自动更新。应该先检查项目是否已经在后台启动（`docker ps`），查看日志（`docker logs api-dev --tail 100`）具体的可以阅读 [docker-compose.yml](docker-compose.yml).
2. 开发完成之后必须进行 检查 -> 测试 -> Lint，以及端到端测试，测试脚本不完善时应完善脚本。
3. 测试规范务必遵守 [testing-guidelines.md](docs/develop-guides/testing-guidelines.md) 中的规范，测试脚本务必放在 backend/test 目录下，并且在提交前确保测试通过。

### 前端开发规范
- 使用 pnpm 管理
- API 接口规范：所有的 API 接口都应该定义在 web/src/apis 下面
- Icon 应该优先从 lucide-vue-next （推荐，但是需要注意尺寸）
- 样式使用 less，非特殊情况必须使用 [base.css](web/src/assets/css/base.css) 中的颜色变量
- UI 设计规范详见 [design](docs/develop-guides/design.md)


### 后端开发规范

```bash
# 代码检查和格式化
make format        # 格式化代码

# 直接在容器内执行命令
docker compose exec api uv run python test/your_script.py  # 放在 test 文件夹
```
注意：
- Python 代码要符合 pythonic 风格
- 尽量使用较新的语法，避免使用旧版本的语法（版本兼容到 3.12+）
- 更新 [roadmap.md](docs/develop-guides/roadmap.md) 文档记录本次修改，多个类似的功能更新已经补充在一起
- 开发完成后务必在 docker 中进行测试，可以读取 .env 获取管理员账户和密码

**其他**：

- 如果需要新建说明文档（仅开发者可见，非必要不创建），则保存在 `docs/vibe` 文件夹下面
- 代码更新后要检查文档部分是否有需要更新的地方，文档的目录定义在 `docs/.vitepress/config.mts` 中

## 提交规范

1. 参考 [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) 规范编写提交信息。
2. 使用中文提交信息，标题简洁明了，描述具体改动内容和原因。

---

# EduNexus / 知枢 二次开发规则

## 项目定位

本项目将在保留 Yuxi 原有技术架构和核心能力的基础上，二次开发为：

**知枢 EduNexus：校园智能知识库 Agent 系统**

英文定位：

**Campus Knowledge Agent Platform**

系统面向高校场景，服务学生、教师和校园管理人员，主要支持：

1. 校园文档解析；
2. 校园知识库问答；
3. 教务通知查询；
4. 课程资料问答；
5. 规章制度问答；
6. 办事流程引导；
7. 多场景校园 Agent 配置。

本项目不是从零重写 Yuxi，而是在 Yuxi 的 RAG、知识图谱、Agent、工具调用、文档解析等能力基础上进行校园场景化改造。

## 品牌规范

项目统一使用以下名称：

- 中文名：知枢
- 英文名：EduNexus
- 完整名称：知枢 EduNexus
- 项目副标题：校园智能知识库 Agent 系统
- 英文副标题：Campus Knowledge Agent Platform

推荐介绍文案：

知枢 EduNexus 是一个面向高校场景的校园智能知识库 Agent 系统，连接校园文档、课程资料、规章制度、教务通知与办事流程，为学生、教师和管理人员提供可追溯、可配置、可扩展的智能问答与办事引导服务。

## 二次开发原则

1. 保留 Yuxi 原有架构，不重构后端核心框架、数据库结构、认证系统和 Docker Compose 核心配置。
2. 优先进行低风险、高展示价值的修改，例如品牌文案、Logo、首页、校园 Agent 模板、示例数据、README。
3. 不删除原项目已有能力，例如 RAG、知识图谱、Skills、MCP、SubAgents、LightRAG 等。
4. 不修改 `.env`、API Key、数据库密码等敏感配置。
5. 不确定文件位置时，必须先搜索项目结构，不要凭空猜测路径。
6. 每次只完成一个明确的小任务，避免一次性大范围修改。
7. 不引入不必要的新依赖。
8. 保持项目原有代码风格、UI 风格和目录边界。

## 修改前必须先输出计划

每次修改代码前，必须先输出：

1. 本次目标；
2. 涉及目录；
3. 预计修改文件；
4. 不会修改的内容；
5. 验证方式；
6. 潜在风险。

在用户确认之前，不要进行大规模修改。

## 修改后必须输出总结

每次修改完成后，必须输出：

1. 实际修改了哪些文件；
2. 每个文件的具体改动；
3. 如何运行和验证；
4. 是否还有残留的旧 Yuxi 品牌文案；
5. 是否存在潜在风险；
6. 建议的 Git 提交信息。

## 校园 Agent 模板方向

后续功能改造优先围绕以下校园 Agent 模板：

1. 校园问答助手；
2. 教务通知助手；
3. 课程资料助手；
4. 规章制度助手；
5. 科研资料助手；
6. 办事流程助手。

这些 Agent 应优先通过已有配置、Prompt、模板机制实现，不要重构 Agent 底层框架。

## 校园问答安全要求

涉及以下问题时，回答必须基于知识库资料，不得编造：

1. 奖学金评定；
2. 保研政策；
3. 考试安排；
4. 请假流程；
5. 转专业流程；
6. 处分条例；
7. 学籍管理；
8. 宿舍管理；
9. 报销、证明、竞赛报名等办事流程。

当知识库资料不足时，应明确说明：

“当前知识库资料不足，建议咨询学校相关部门或以学校官方文件为准。”

## 示例数据要求

如果需要添加校园知识库示例文档，可以放在合适的 `docs`、`examples` 或项目已有示例目录中。

示例文档必须注明：

“本文档仅用于 EduNexus 系统演示，不代表任何真实学校的正式政策，具体政策以学校官方文件为准。”

不要为了示例数据修改数据库结构。

## Logo 与静态资源要求

Logo、favicon、网页左上角图标等资源修改时：

1. 先搜索项目中已有的 logo、favicon、icon、brand 相关文件；
2. 不直接删除旧文件，优先替换引用或保留备份；
3. 新图标命名建议使用：
   - `edunexus-logo.png`
   - `edunexus-icon.png`
   - `favicon.ico`
   - `favicon.svg`
4. 保证浏览器标签页、登录页、导航栏、首页展示使用统一品牌；
5. 不修改后端逻辑。

## 验证要求

根据修改范围选择验证方式：

1. 文案、Logo、README 类修改：至少进行前端页面检查和浏览器显示检查；
2. 前端组件修改：执行前端 lint / build；
3. 后端逻辑修改：在 Docker 容器中执行相关测试；
4. 不要为了纯文案或静态资源修改强行新增复杂测试脚本；
5. 修改完成后检查是否还有明显的旧品牌文案残留。

## README 要求

README 后续应改造为 EduNexus 项目说明，但必须保留对原开源项目 Yuxi 的说明和致谢。

README 中不能夸大为完全自研，应明确说明：

“本项目基于开源 Yuxi 框架进行二次开发，面向高校场景进行了品牌、场景、Agent 模板、示例数据和文档层面的定制化改造。”

## 禁止事项

除非用户明确要求，否则不要修改：

1. 数据库表结构；
2. 用户认证和权限逻辑；
3. Docker Compose 核心配置；
4. 后端核心 Agent 执行框架；
5. RAG / KG / MCP / Skills / SubAgents 底层能力；
6. `.env` 和密钥相关文件；
7. 原项目许可证和开源声明。

补充开发规范请参考 @AGENTS.md。