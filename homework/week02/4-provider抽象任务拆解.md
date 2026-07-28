# Tasks: Provider——对接大模型的统一入口（第16节）

**Input**: Design documents from `/specs/001-provider-abstraction/`

**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: 包含测试任务——spec 的 acceptance scenarios 要求可验证的测试用例。

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: 项目初始化和基础结构搭建

- [ ] T001 确认 `spring-ai-openai:1.0.0-M6` 构件在 BOM 中可解析：`mvn dependency:tree -pl oryxos-provider | grep spring-ai-openai`
- [ ] T002 在 `oryxos-provider/pom.xml` 新增 `org.springframework.ai:spring-ai-openai` 依赖（版本由已锁定 BOM 管理）
- [ ] T003 [P] 核实 M6 构造签名可用：javap 检查 `OpenAiApi(String, String)` 和 `OpenAiChatModel(OpenAiApi)` 存在
- [ ] T004 [P] 补 `OryxTool.java` 的 `getInputSchema()` 方法（`oryxos-core/src/main/java/io/oryxos/core/OryxTool.java`）

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: 所有用户故事共享的基础设施——必须先完成才能开始任何用户故事

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T005 创建 `Profile.java` 全字段记录类（`oryxos-core/src/main/java/io/oryxos/core/profile/Profile.java`）：含 identity/provider/tools/skills/mcpServers/notifyChannels/schedules/bootstrap/settings 嵌套记录，集合字段防御性拷贝
- [ ] T006 创建 `ProvidersProperties.java` 全局配置类（`oryxos-provider/src/main/java/io/oryxos/provider/ProvidersProperties.java`）：`@ConfigurationProperties("oryxos")`，解析 provider 清单含 name/apiKey/baseUrl，启动校验（key 解析后为空→点名报错、name 重复→点名报错、baseUrl 空白→点名报错）
- [ ] T007 创建 `ProviderChatModelFactory.java`（`oryxos-provider/src/main/java/io/oryxos/provider/ProviderChatModelFactory.java`）：按配置逐条手工构造 `Map<String, ChatModel>`（`new OpenAiApi(baseUrl, apiKey)` + `new OpenAiChatModel(api)`），mock 名走 `MockChatModel`
- [ ] T008 创建 `LlmCall.java` JPA 实体（`oryxos-storage/src/main/java/io/oryxos/storage/LlmCall.java`）：映射 `llm_calls` 表，字段 snake_case → 列名对齐 data-model.md
- [ ] T009 创建 `LlmCallRepository.java`（`oryxos-storage/src/main/java/io/oryxos/storage/LlmCallRepository.java`）：`JpaRepository<LlmCall, Long>`
- [ ] T010 编写 `schema.sql` 手工建表脚本（`oryxos-storage/src/main/resources/schema.sql`）：`CREATE TABLE IF NOT EXISTS llm_calls (...)`，按 data-model.md 字段清单
- [ ] T011 [P] 创建 `LlmCallRepositoryTest.java`（`oryxos-storage/src/test/java/io/oryxos/storage/LlmCallRepositoryTest.java`）：`@DataJpaTest` + 显式执行 `schema.sql` + SQLite 临时文件库，验证写读完整字段
- [ ] T012 [P] 创建 `ProfileLoader.java`（`oryxos-core/src/main/java/io/oryxos/core/profile/ProfileLoader.java`）：扫 `.oryxos/profiles/*.yaml`，SnakeYAML 反序列化，单个文件解析/校验失败→记 ERROR 跳过不阻断其余
- [ ] T013 [P] 创建 `ProfileRegistry.java`（`oryxos-core/src/main/java/io/oryxos/core/profile/ProfileRegistry.java`）：`Map<String, Profile>` 内存索引，`register/get/all/exists`
- [ ] T014 [P] 创建 `ProfileLoaderTest.java`（`oryxos-core/src/test/java/io/oryxos/core/profile/ProfileLoaderTest.java`）：坏 YAML 跳过其余可用、合法 Profile 正确解析、全字段序列化验证
- [ ] T015 创建 `ProfileValidationException.java`（`oryxos-core/src/main/java/io/oryxos/core/profile/ProfileValidationException.java`）

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - 多 Provider 并存，按 Agent 配置精确路由 (Priority: P1) 🎯 MVP

**Goal**: 两 provider 并存，调用精确路由到 Profile 声明的 provider 和 model，工具调用请求原样透传、零执行

**Independent Test**: 配置两家 provider，各发一次调用，验证命中目标家、另一家零调用；附带工具 schema 调用，验证工具调用请求原样透传

### Implementation for User Story 1

- [ ] T016 [P] [US1] 创建 `ProviderNotFoundException.java`（`oryxos-provider/src/main/java/io/oryxos/provider/ProviderNotFoundException.java`）
- [ ] T017 [P] [US1] 创建 `ToolSchemaAdapter.java`（`oryxos-provider/src/main/java/io/oryxos/provider/ToolSchemaAdapter.java`）：`OryxTool` → Spring AI `FunctionCallback` 列表，`call` 实现抛 `IllegalStateException`（proxy 模式下框架不调，抛出为二道保险）
- [ ] T018 [US1] 创建 `ProviderService.java` 接口（`oryxos-core/src/main/java/io/oryxos/core/provider/ProviderService.java`）：`chat(sessionId, Profile, ProviderRequest)` 签名
- [ ] T019 [US1] 创建 `ProviderRequest.java`（`oryxos-provider/src/main/java/io/oryxos/provider/ProviderRequest.java`）：轻量载体含消息文本 + `List<OryxTool>` 可用工具
- [ ] T020 [US1] 实现 ProviderService：显式 name→ChatModel 映射路由、按 Profile 选 model/temperature、`proxyToolCalls=true` 关闭自动执行、工具 schema 挂载（`oryxos-provider/src/main/java/io/oryxos/provider/SpringAiProviderServiceImpl.java`）
- [ ] T021 [US1] 创建 `ProviderServiceTest.java`（`oryxos-provider/src/test/java/io/oryxos/provider/ProviderServiceTest.java`）：双 provider 不串台（verify 另一家 never）；未知名抛 `ProviderNotFoundException` 含名字；带工具 schema 调用 `proxyToolCalls=true`
- [ ] T022 [US1] 创建 `ToolSchemaAdapterTest.java`（`oryxos-provider/src/test/java/io/oryxos/provider/ToolSchemaAdapterTest.java`）：OryxTool→FunctionCallback 翻译正确性

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - 每次调用可审计，成败都留痕 (Priority: P2)

**Goal**: 每次调用落一条完整的 llm_calls 审计记录；失败路径先写记录后抛异常

**Independent Test**: 发起成功调用→审计记录完整字段；发起失败调用（无效凭证）→审计 success=false 含 error_message

### Implementation for User Story 2

- [ ] T023 [P] [US2] 创建 `LlmCallAuditor.java` 接口（`oryxos-provider/src/main/java/io/oryxos/provider/LlmCallAuditor.java`）：`record(sessionId, provider, model, usage, success, errorMessage, durationMs)`
- [ ] T024 [P] [US2] 创建 `JpaLlmCallAuditor.java`（`oryxos-storage/src/main/java/io/oryxos/storage/JpaLlmCallAuditor.java`）：`LlmCallAuditor` 的 JPA 实现，内部 catch 自身失败→记 ERROR 日志、不阻断调用
- [ ] T025 [US2] 在 `SpringAiProviderServiceImpl.chat()` 中集成审计：调用前后计耗时，成功→落 `success=true`+token 用量，失败→落 `success=false`+失败原因，再抛异常（`oryxos-provider/src/main/java/io/oryxos/provider/SpringAiProviderServiceImpl.java`）
- [ ] T026 [US2] 在 `ProviderServiceTest.java` 中新增：调用失败_审计 success=false 含 error_message；mock Auditor 验证记录条数=1（`oryxos-provider/src/test/java/io/oryxos/provider/ProviderServiceTest.java`）

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - 配置即运维：换模型零代码，坏配置不拖垮系统 (Priority: P3)

**Goal**: 换模型只改 Profile 的 model 字段；坏 YAML 不阻断其余 Agent；凭证从环境变量注入，代码/配置/日志零明文

**Independent Test**: 改 model 重启后调用命中新 model；一个坏 YAML 其余 Profile 正常；grep 全代码/配置零明文 key

### Implementation for User Story 3

- [ ] T027 [US3] 在 `ProfileLoader.java` 中强化 SnakeYAML 解析容错：非法 YAML→记 ERROR 含文件名、跳过、继续其余（SC-007）（`oryxos-core/src/main/java/io/oryxos/core/profile/ProfileLoader.java`）
- [ ] T028 [US3] 在 `ProfileLoader.java` 中强化校验：provider.name 不在全局清单→抛 `ProfileValidationException` 含名字（FR-002）（`oryxos-core/src/main/java/io/oryxos/core/profile/ProfileLoader.java`）
- [ ] T029 [US3] 在 `ProfileLoaderTest.java` 新增：改 model 重启后调用命中新 model；坏 YAML→其余可用（`oryxos-core/src/test/java/io/oryxos/core/profile/ProfileLoaderTest.java`）
- [ ] T030 [US3] 创建 `ProviderSmokeIT.java`（`oryxos-provider/src/test/java/io/oryxos/provider/ProviderSmokeIT.java`）：`@Tag("integration")`，真调一次 deepseek，拿到响应，审计 +1 条 success=true

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: 影响多个用户故事的收尾工作

- [ ] T031 运行 `mvn clean verify`，确认全量单测 + 静态检查（P3C/SpotBugs/FindSecBugs/PMD/Spotless/Checkstyle/OWASP）全绿
- [ ] T032 [P] 运行 `grep -rn "sk-" --include="*.java" --include="*.yaml" oryxos-*/src` 确认结果为 0（零明文凭证，SC-006）
- [ ] T033 [P] 按 `quickstart.md` 执行全部对照验证场景（双 provider 不串台、错误名显式报错、失败也留痕、自动执行关闭、坏 Profile 不阻断、手工建表可存可读）
- [ ] T034 更新 `CLAUDE.md`：记录 `spring-ai-openai:1.0.0-M6` 依赖已落地、`OryxTool.getInputSchema()` 已补、`openai` 预留 provider 名已就绪

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - US1 (P1): 核心路由，启动后可立即开始
  - US2 (P2): 依赖 US1 的调用链路存在，可在 US1 完成后开始
  - US3 (P3): 依赖 US1/US2 的机制建立，可随后开始
- **Polish (Phase 6)**: Depends on all user stories complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Depends on US1（审计写入需要调用链路；Auditor 接口可并行创建）
- **User Story 3 (P3)**: Depends on US1 + US2（配置容错建立在 Profile 加载体系上；冒烟需要真实调用+审计）

### Within Each User Story

- Models/entities before services（Profile → ProviderService, LlmCall → LlmCallAuditor）
- Core implementation before tests
- Unit tests before integration/smoke
- Story complete before moving to next priority

### Parallel Opportunities

- T003, T004 可并行（不同文件）
- T011, T012, T013, T014 可并行（Foundational 内不同模块）
- T016, T017 可并行（不同文件）
- T023, T024 可并行（接口 + JPA 实现分离）
- T032, T033 可并行（不同验证类别）

---

## Parallel Example: User Story 1

```bash
# Launch all parallel implementation tasks for US1:
Task: "T016 [P] [US1] Create ProviderNotFoundException in oryxos-provider/.../ProviderNotFoundException.java"
Task: "T017 [P] [US1] Create ToolSchemaAdapter in oryxos-provider/.../ToolSchemaAdapter.java"

# Then sequential:
Task: "T018 [US1] Create ProviderService interface in oryxos-core/.../ProviderService.java"
Task: "T019 [US1] Create ProviderRequest in oryxos-provider/.../ProviderRequest.java"
Task: "T020 [US1] Implement SpringAiProviderServiceImpl (depends on T018, T019, T016, T017)"
Task: "T021 [US1] Create ProviderServiceTest"
Task: "T022 [US1] Create ToolSchemaAdapterTest"
```

---

## Implementation Strategy

### MVP First (User Story 1 + Foundational)

1. Complete Phase 1: Setup（依赖核实 + OryxTool 补全）
2. Complete Phase 2: Foundational（Profile 体系 + Provider 工厂 + schema.sql）
3. Complete Phase 3: User Story 1（路由调用 + 工具翻译）
4. **STOP and VALIDATE**: `ProviderServiceTest` 全绿 — 双 provider 不串台、未知名抛异常、proxyToolCalls=true
5. Demo: 配置两家 provider，各发一次调用验证精确路由

### Incremental Delivery

1. Setup + Foundational → 基础就绪
2. + US1 → 测试独立 → Demo（MVP! 多 provider 路由可用）
3. + US2 → 测试独立 → Demo（审计记录完整）
4. + US3 → 测试独立 → Demo（配置即运维 + 冒烟真调）
5. + Polish → `mvn clean verify` 全绿，交付

### Parallel Team Strategy

若有多个开发者：
1. 一起完成 Setup + Foundational
2. Foundational 完成后：
   - Developer A: US1（ProviderService 核心路由）
   - Developer B: US2 并行准备（Auditor 接口 + JPA 实现可并行创建）
3. US1 完成后 Developer A 接入 US2 审计集成；Developer B 推进 US3 配置容错
4. 全部完成后一起 Polish

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- 凭证仅环境变量——代码/配置/YAML 不含明文 key（SC-006）
- 审计写入自身失败不阻断主链路（research D5）
- Temperature 缺省不传该参数（research D6）
- `LlmCallRepositoryTest` 走 SQLite 临时文件库+手工 schema.sql，不用 H2（research D7）
- T004 补 `OryxTool.getInputSchema()` 是软门禁：需在 tasks 停点请用户确认（research D4）
- T019 创 `ProviderRequest` 是软门禁：需在 tasks 停点请用户确认（research D8）
