# 智能招聘平台 · 设计文档

- **日期**：2026-05-21
- **状态**：已评审通过设计，待编写实现计划
- **范围**：第一期 MVP（方案 B · 标准 MVP）

---

## 1. 项目定位

一个**企业内部招聘工具**——本质是「企业招聘门户 + ATS（申请人追踪系统）」：

- **求职者**：投递这家公司的外部候选人。
- **招聘方**：这家公司的 HR 团队，带角色区分。
- **单租户**：只服务一家公司，不做多公司数据隔离。
- 求职者端与招聘方端共享同一套「岗位 / 简历 / 投递」数据，因此作为**一个项目分期建设**，而非拆成独立子项目。

---

## 2. 范围（第一期 MVP = 方案 B）

### 包含

- 账户与认证体系（求职者 + HR，HR 带 RBAC 角色）
- 求职者：注册、个人信息补全、简历上传、岗位浏览与筛选、投递、投递进度追踪
- 招聘方：AI 辅助生成 JD、JD 发布与管理、岗位投递查看与匹配度排序、简历批量上传、人才库、简历批量下载、投递状态流转、HR 账户管理
- 五项 AI 能力：AI 生成 JD、简历解析、简历摘要、匹配度打分、自然语言查人才库

### 不包含（留二期 = 方案 C）

- 岗位筛选的 AI 对话问答、岗位智能推荐
- 站内消息 / 通知中心
- 面试安排与面试官协作
- 招聘漏斗看板
- 候选人标签 / 备注 / 评分
- 人才库的向量语义检索（pgvector）

---

## 3. 总体架构

```
┌─────────────────────────────────────────────────────┐
│  两个独立 React 前端项目                                │
│  recruit-portal（求职者端）  │  recruit-admin（招聘方端）  │
│         可选共享包：TypeScript 类型 + API client          │
└─────────────────────────┬───────────────────────────┘
                          │ REST + JWT
┌─────────────────────────┴───────────────────────────┐
│  Spring Boot 单体后端（按模块分包）                       │
│  auth │ candidate │ job │ application                  │
│  talentpool │ ai │ file                                │
├──────────────────────────────────────────────────────┤
│  AI 模块：LlmClient 抽象 + Prompt 模板                    │
│  → 商业 LLM API（HTTP）                                  │
└──────┬───────────────────────────┬───────────────────┘
       │                           │
  PostgreSQL                  文件存储（简历原件）
                              本地磁盘，抽象成 FileStorage 接口
```

### 关键设计点

1. **前端两个独立项目**：`recruit-portal` 与 `recruit-admin` 各自独立的 React 应用、独立部署。建议抽一个轻量共享包存放 TypeScript 类型定义与 API client，避免两边重复（非强制）。

2. **认证与权限**：JWT。两类用户——求职者（`CANDIDATE`）与 HR。HR 带 RBAC 角色：`ADMIN`、`RECRUITER`，并预留 `INTERVIEWER`（第一期不赋专属功能，留二期）。

3. **AI 调用统一收口**：所有 AI 能力都经 `ai` 模块的 `LlmClient` + Prompt 模板，业务代码不直接发起 HTTP。换模型、加缓存、记成本都只改一处。

4. **异步处理**：耗时的 LLM 操作（批量解析、匹配排序）用 Spring `@Async` + 数据库状态字段，前端轮询进度，**不引入消息队列**。

5. **简历文本抽取**：上传的 PDF/Word 用 Apache Tika 抽成纯文本再喂给 LLM；原件存文件存储，文本与解析结果存库。

6. **文件存储**：本地磁盘，代码抽象成 `FileStorage` 接口，将来可平滑切换 MinIO/S3。

---

## 4. 技术栈

| 层 | 选型 |
|---|---|
| 后端 | Java + Spring Boot（单体）、Spring Security |
| 数据库 | PostgreSQL |
| 前端 | React（两个独立项目） |
| 文件抽取 | Apache Tika |
| 文件存储 | 本地磁盘（`FileStorage` 接口抽象） |
| LLM | 商业 LLM API（按量付费） |
| 测试 | JUnit、MockMvc、Testcontainers |

---

## 5. 数据模型（PostgreSQL）

| 实体 | 作用 | 关键字段 |
|---|---|---|
| **account** | 登录账户 | id, email, password_hash, user_type（CANDIDATE/HR）, enabled, created_at |
| **candidate_profile** | 求职者资料 | account_id, 姓名, 电话, 城市, 求职意向（期望岗位/薪资/地点）, education/work/skills（jsonb） |
| **hr_user** | HR 用户 | account_id, 姓名, role（ADMIN/RECRUITER/INTERVIEWER）, department |
| **resume** | 简历 | id, candidate_id（**可空**）, source（CANDIDATE_UPLOAD/HR_BATCH）, batch_id（**可空**）, 文件信息（path/name/type/size）, extracted_text, parsed_json, parse_status, ai_summary, ai_highlights, ai_risks, is_primary, created_at |
| **job** | 岗位 JD | id, title, department, location, salary_min, salary_max, employment_type, description, requirements, status（DRAFT/PUBLISHED/CLOSED）, created_by, created_at |
| **application** | 投递记录 | id, job_id, resume_id, candidate_id, status, match_score（可空）, match_reason（可空）, match_status, applied_at |
| **application_status_history** | 投递状态变更历史 | id, application_id, from_status, to_status, changed_at, changed_by |
| **llm_call_log** | LLM 调用记录 | id, capability, provider, model, prompt_tokens, completion_tokens, total_tokens, latency_ms, status（SUCCESS/FAILED）, created_at |

### 关键设计决定

1. **`resume.candidate_id` 可空 + `source` 字段**——同一张表同时承载「求职者自己上传的简历」与「HR 批量上传的无主简历」，两者都进人才库。

2. **人才库不单独建表**——它是 resume 全集之上的「检索能力」（常规筛选 + 自然语言查询），不造冗余结构。

3. **AI 摘要/亮点/风险是 `resume` 字段**，不单独建表；AI 解析的结构化结果存 `resume.parsed_json`。

4. **批量上传不建 batch 表**——`resume.batch_id` 标识同一批，进度靠按 `parse_status` 分组统计。

5. **投递进度追踪**靠 `application.status` + `application_status_history` 子表，求职者可见完整时间线。

6. **教育/工作/技能经历用 jsonb 列**存，不拆子表——自然语言查人才库走 LLM，不依赖结构化列。

7. **`llm_call_log`** 记录每次 LLM 调用的 token 数与耗时，用于观测 AI 成本。

枚举说明：
- `application.status`：SUBMITTED / VIEWED / IN_PROGRESS / REJECTED（第一期集合，二期可扩展）。
- `parse_status` 与 `match_status`：PENDING / PROCESSING / DONE / FAILED。

---

## 6. 功能模块

### 求职者端（recruit-portal）

- **注册 / 登录**
- **简历上传 + AI 解析回填**——上传后 AI 解析，自动预填个人信息表单
- **个人信息补全**——也支持纯手动填写/修改
- **岗位浏览与筛选**——列表 + 常规筛选（地点/部门/薪资）
- **投递**——选一份简历投某岗位
- **我的投递**——进度时间线追踪

### 招聘方端（recruit-admin）

- **登录**（HR，按 RBAC）
- **AI 辅助生成 JD**——问答给关键信息 → AI 生成草稿 → 编辑 → 发布
- **JD 管理**——列表、发布/关闭
- **岗位投递查看**——简历按匹配度排序，每份带 AI 摘要 + 亮点/风险 + 匹配理由
- **简历批量上传**——异步解析入人才库
- **人才库**——浏览全部简历 + 自然语言查询
- **简历批量下载**——勾选导出 zip
- **投递状态流转**——HR 改状态，求职者端实时可见
- **账户管理**（仅 ADMIN）——管理 HR 账户与角色

### 后端模块分包

`auth / candidate / job / application / talentpool / ai / file`

---

## 7. 关键数据流

### ① 简历上传 → AI 解析回填（单份，同步）

求职者上传文件 → 后端存原件 + Tika 抽文本 → LLM 解析成结构化 JSON → 返回前端预填个人信息表单 → 求职者核对修改 → 存入 `candidate_profile`。单份解析耗时秒级，前端 loading 等待即可。

### ② 投递 + 招聘端按需匹配排序（异步）

求职者投递 → 仅建 `application`（status=SUBMITTED），**不算匹配度**。
HR 在招聘端打开某岗位的投递列表 → 触发对该岗位下投递简历的匹配度计算（LLM，针对尚未计算的投递；或点「重新计算」全量重算）→ 异步批量算完，写回 `application.match_score / match_reason / match_status` → 按 `match_score` 排序展示。

匹配度按需计算、由招聘端触发，只对 HR 真正查看的岗位消耗 LLM 成本。

### ③ 简历批量上传（异步）

HR 上传多个文件 → 建 N 条 `resume`（parse_status=PENDING, source=HR_BATCH, 同一 `batch_id`）→ 异步逐个：抽文本 → AI 解析 → AI 生成摘要/亮点/风险 → parse_status=DONE → 前端用 `batch_id` 轮询进度（按 parse_status 统计）。完成后这些简历进入人才库。单份失败标记 FAILED，不拖累其他。

---

## 8. AI 服务层

`ai` 模块对外提供 **5 个能力**，业务代码只调 service 方法：

| 能力 | 输入 → 输出 |
|---|---|
| `generateJobDescription` | 岗位关键信息 → JD 草稿（结构化：职责/要求/薪资等） |
| `parseResume` | 简历纯文本 → 结构化 JSON（教育/工作/技能） |
| `summarizeResume` | 简历文本 → `{summary, highlights[], risks[]}` |
| `scoreMatch` | 简历文本 + JD → `{score 0–100, reason}` |
| `searchTalentPool` | 自然语言查询 → 命中的候选人列表 |

### 底座 `LlmClient`

统一封装 HTTP 调用、超时、重试、错误处理，并在每次调用后写 `llm_call_log`（token 数 + 耗时）。换 provider 只改这一处。Prompt 用模板文件管理，每个能力一个模板。

### 关键设计决定

1. **结构化输出**：解析/摘要/打分都要求 LLM 返回 JSON——使用商业 API 的 JSON mode / structured output，并对返回做 schema 校验；非法 JSON 触发重试。

2. **自然语言查人才库 = 结构化解析方案**：LLM 先把自然语言查询（如「5 年 Java、在上海」）解析成结构化筛选条件（技能/年限/地点）→ 查 `parsed_json` 的 jsonb → 返回结果。简单可靠、不引入新组件。向量语义检索（pgvector）留二期。

3. **缓存即省钱**：解析结果、摘要、匹配分都落库，不重复调 LLM；`llm_call_log` 持续观测成本。

4. **失败隔离**：LLM 超时/失败/非法返回 → 重试 N 次 → 仍失败则该项标记 `FAILED`，前端可见且可手动重试；批量中单份失败不影响其他。

5. **Prompt 注入防护**：简历是用户上传内容，喂给 LLM 时用明确分隔标记包裹用户内容、系统指令置顶——第一期做基础防护。

---

## 9. 错误处理

- **全局异常处理**：`@RestControllerAdvice` 统一拦截，返回一致的错误结构（`code / message / details`）；区分业务异常与系统异常。
- **异步任务状态**：`parse_status`、`match_status` 用枚举（PENDING/PROCESSING/DONE/FAILED），前端轮询可见，FAILED 可手动重试。
- **文件上传**：类型白名单（PDF/docx）、大小上限、Tika 抽取失败兜底（标记 resume 为 FAILED，不中断流程）。

---

## 10. 安全（简历是敏感 PII，重点）

- **认证**：JWT；密码 BCrypt 哈希。
- **授权**：Spring Security + RBAC。求职者端与招聘端 API **路径隔离**（`/api/portal/*` vs `/api/admin/*`），求职者无论如何打不到 HR 接口。
- **数据隔离**：求职者只能读自己的简历与投递；HR 按角色（ADMIN 可管账户，RECRUITER 做日常招聘）。
- **简历文件**：存储目录不可被 URL 直接访问，下载一律走鉴权接口；文件用生成的 ID 命名，防路径穿越。
- **合规提示**：简历内容会发往第三方 LLM——注册/上传时向求职者明示「简历将经 AI 处理」。
- **Prompt 注入防护**：见第 8 节。

---

## 11. 测试

- **单元测试**：service 业务逻辑；AI 模块用 mock `LlmClient`，不真打 API；Prompt 模板渲染单测。
- **集成测试**：repository 层用 Testcontainers PostgreSQL。
- **API 测试**：MockMvc 覆盖鉴权——重点验证「求职者打 HR 接口返回 403」。
- **端到端关键路径**：注册 → 传简历 → 投递；HR 生成 JD → 发布 → 看匹配排序。
- **前端**：组件测试 + 关键流程，第一期轻量即可。

---

## 12. 部署

单机部署：后端 jar + PostgreSQL + 两个前端静态站。LLM API key、文件存储路径走环境变量/配置文件。

---

## 13. 二期展望（方案 C）

第一期跑通后可扩展：岗位筛选 AI 对话问答 / 智能推荐、站内消息通知中心、面试安排与面试官协作、招聘漏斗看板、候选人标签/备注/评分、人才库 pgvector 语义检索。
