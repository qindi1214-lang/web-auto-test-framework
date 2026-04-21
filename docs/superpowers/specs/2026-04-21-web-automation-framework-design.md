# Web 前端自动化测试框架设计

## 背景

该框架用于 Web 系统的自动化测试。测试用例以 Markdown 文件编写，一个 Markdown 文件可以包含多个测试用例，格式不要求完全统一，但需要包含执行所需的关键信息。

框架会把 Markdown 测试用例转换成统一的内部模型，使用 Playwright 执行页面操作，对比预期结果和实际结果，为成功和失败用例采集关键截图，并生成 HTML 测试报告。

## 目标

- 支持一个 Markdown 文件包含多个测试用例。
- 支持结构化步骤和业务自然语言混合描述。
- 支持基于 Playwright 执行已部署 Web 页面。
- 支持从 Git 前端源码仓库、已部署 Web 地址，或两者结合识别页面元素。
- 支持通过 API、数据库、UI 三种方式执行前置条件。
- 支持基于 token 的登录和角色切换。
- 支持 UI 断言和接口断言。
- 成功和失败用例都采集关键截图。
- 生成带证据和失败详情的静态 HTML 报告。

## 非目标

- 不要求测试编写人员在 Markdown 中提供 CSS selector 或 XPath。
- 不依赖单一固定 Markdown 模板。
- 初始版本不包含测试管理平台集成。

## 推荐方案

采用标准化中间模型：

```text
Markdown 测试用例
-> 规则解析 + LLM 兜底
-> 标准 JSON 用例模型
-> 前置条件执行器
-> Playwright 执行引擎
-> UI/API 断言比对器
-> HTML 报告
```

这种方式可以保持执行过程稳定，同时兼容灵活的 Markdown 输入。LLM 默认用于结构化理解和歧义元素选择；在规则执行和 locator 识别无法覆盖时，也可以作为可配置的浏览器直接执行者，但必须通过框架封装的 Playwright 能力执行，并持续记录动作、截图、断言证据和失败原因。

## 架构设计

### Markdown 输入层

输入层读取 Markdown 文件，并把一个文件拆分成多个测试用例。拆分依据包括标题、测试用例编号、用例名称、关键字段和常见中文字段别名。

通常支持提取以下内容：

- 页面路径
- 角色、账号、密码
- 前置条件
- 操作步骤
- 预期结果
- 清理步骤
- 优先级和标签，如果用例中提供

### 解析与标准化层

解析分为三个阶段：

1. 将 Markdown 拆分成测试用例块。
2. 通过确定性规则和同义词词典提取已知字段。
3. 当规则解析不完整或存在歧义时，使用 LLM 兜底。

输出结果是标准 JSON 模型。后续执行模块只消费该模型，不直接依赖原始 Markdown 格式。

### 认证层

认证采用 token 方式。每个测试用例可以提供不同角色对应的账号和密码。执行用例前或切换角色时，框架调用：

```http
GET /simple-user-center-server/userCenter/login
```

请求体：

```json
{
  "userName": "{{userName}}",
  "passWord": "{{passWord}}"
}
```

token 从以下路径读取：

```text
$.data.token
```

框架按角色缓存 token，并把当前角色 token 注入接口请求和浏览器上下文。浏览器注入方式可配置，例如 localStorage、sessionStorage、cookie 或请求 header。

默认登录请求遵循现有系统约定：使用 `GET` 方法，并在请求体中传递 `userName` 和 `passWord`。如果目标环境要求把参数放到 query 中，参数位置应可配置，测试用例本身不需要调整。

### 页面元素识别层

Markdown 用例只需要描述页面路径和操作对象，例如“点击新增按钮”。框架负责把操作对象解析成 Playwright locator。

元素发现支持三种模式：

- 源码模式：读取 Git 仓库，提取路由文件、组件、可见文本、label、placeholder、data-testid 和按钮文案。
- 运行时模式：打开已部署页面，扫描 DOM、可见文本、role、label、placeholder 和可访问性数据。
- 混合模式：先用源码发现候选元素，再到运行中页面校验。默认推荐混合模式。

Locator 生成优先级：

1. `data-testid`
2. `getByRole`
3. `getByLabel`
4. `getByPlaceholder`
5. `getByText`
6. CSS selector
7. XPath，仅作为最后兜底

当多个候选元素都匹配时，框架按可见性、role、文本相似度、当前页面上下文、源码和运行时置信度排序。如果仍有歧义，只把候选元素列表交给 LLM 选择，并要求返回选择理由和置信度。

识别成功的 locator 会按页面路径和目标别名缓存。缓存 locator 执行失败时，框架会重新发现元素并更新缓存。

### LLM 浏览器执行层

LLM 可以作为浏览器直接执行者，用于处理规则步骤难以覆盖的复杂自然语言操作。该能力默认作为兜底执行模式，而不是首选路径。

适用场景：

- Markdown 步骤是较长业务自然语言，无法稳定拆成单一标准动作。
- 页面元素识别存在低置信度歧义，候选元素不足以直接生成 locator。
- 用例描述包含动态探索类操作，例如“找到刚创建的数据并进入详情”。
- 临时页面结构变化导致规则执行失败，但页面仍可通过语义理解完成操作。

执行约束：

- LLM 只能调用框架提供的受控浏览器动作，例如点击、输入、选择、等待、读取文本、截图和请求接口。
- LLM 每次动作都必须输出结构化动作记录，包含意图、目标、实际 locator 或候选元素、执行结果和置信度。
- LLM 不能绕过认证、前置条件、断言、截图和报告链路。
- LLM 直接执行后的关键状态仍需要通过断言层做预期和实际结果比对。
- 低置信度动作需要在报告中标记，必要时中止并提示人工确认。

推荐执行优先级：

1. 标准化动作 + 已缓存 locator。
2. 标准化动作 + 重新识别 locator。
3. LLM 从候选元素中选择 locator。
4. LLM 直接浏览器执行。

### 前置条件层

前置条件支持：

- API 造数
- 数据库造数
- UI 页面造数

前置条件的输出可以保存到运行时变量池。后续步骤可以通过模板表达式引用变量，例如 `{{userId}}` 或 `{{timestamp}}`。

### Playwright 执行引擎

执行引擎按顺序运行标准化后的步骤。支持的动作类型包括：

- `goto`
- `click`
- `fill`
- `select`
- `check`
- `upload`
- `wait`
- `switchRole`
- `request`
- `extract`
- `assert`

执行流程：

1. 加载标准测试用例模型。
2. 使用当前角色登录，并从 `data.token` 读取 token。
3. 将 token 注入浏览器上下文和接口请求上下文。
4. 执行前置条件。
5. 访问用例声明的页面路径。
6. 将每个操作目标解析为 Playwright locator。
7. 执行步骤。
8. 采集关键截图。
9. 执行 UI 和 API 断言。
10. 执行清理逻辑。
11. 持久化步骤结果和证据。

### 断言层

UI 断言支持：

- 文本包含或等于
- 元素可见或不可见
- 表格行或列内容
- 表单值
- 按钮启用或禁用
- 页面 URL
- 弹窗或提示消息

接口断言支持：

- HTTP 状态码
- JSONPath 字段比对
- 字段存在或不存在
- 等于、包含、大于、小于
- 数组长度
- 简单 schema 校验

每个断言都会保存预期值、实际值、状态和证据引用。

### 截图策略

成功和失败用例都会采集截图，但只采集关键截图。

默认规则：

- 普通操作步骤默认不截图。
- 断言步骤默认截图。
- 失败步骤强制截图。
- 成功用例至少保留一张最终关键截图。
- 失败用例保留失败时截图和最近一张关键截图。

步骤可以覆盖默认配置：

```json
{
  "screenshot": true
}
```

或：

```json
{
  "screenshot": "on_assertion"
}
```

截图存储目录：

```text
reports/latest/assets/screenshots/
```

### HTML 报告层

报告生成为静态 HTML，可以本地打开。

报告内容包括：

- 总览：总用例数、通过数、失败数、跳过数、通过率、执行耗时。
- 用例列表：支持按模块、标签、优先级、角色、状态筛选。
- 用例详情：前置条件、步骤、断言、截图、请求和响应证据。
- 每个断言的预期值和实际值对比。
- 成功和失败用例的关键截图。
- 失败分类、失败步骤、错误堆栈和最近关键截图。
- 环境信息：base URL、源码分支、执行时间、浏览器版本。
- 原始 Markdown 来源文件和用例标题。

推荐输出结构：

```text
reports/
  latest/
    index.html
    assets/
      screenshots/
      responses/
      traces/
  history/
```

失败用例保留 Playwright trace，便于回放和定位问题。

## 标准用例模型

示例：

```json
{
  "application": {
    "baseUrl": "https://test.example.com",
    "source": {
      "type": "git",
      "repo": "https://git.example.com/frontend/project.git",
      "branch": "develop",
      "rootDir": "apps/web"
    },
    "elementDiscovery": {
      "mode": "hybrid",
      "cache": true,
      "fallbackToLLM": true
    },
    "execution": {
      "defaultMode": "deterministic",
      "allowLLMBrowserExecution": true,
      "llmBrowserExecutionPolicy": "fallback-only",
      "minimumConfidence": 0.8
    }
  },
  "auth": {
    "loginEndpoint": "/simple-user-center-server/userCenter/login",
    "method": "GET",
    "tokenPath": "$.data.token",
    "inject": {
      "apiHeader": "Authorization",
      "browserStorage": "localStorage",
      "storageKey": "token"
    }
  },
  "suite": {
    "id": "user-management",
    "name": "用户管理测试",
    "source": "cases/user-management.md"
  },
  "cases": [
    {
      "id": "TC-001",
      "title": "新增用户成功",
      "priority": "P1",
      "tags": ["用户管理", "新增"],
      "accounts": [
        {
          "role": "admin",
          "userName": "admin_test",
          "passWord": "******"
        }
      ],
      "pagePath": "/users",
      "preconditions": [
        {
          "type": "api",
          "name": "创建组织",
          "endpoint": "/api/orgs",
          "method": "POST",
          "body": {
            "name": "org_{{timestamp}}"
          },
          "save": {
            "orgId": "$.data.id"
          }
        }
      ],
      "steps": [
        {
          "id": "S1",
          "action": "click",
          "targetAlias": "新增按钮",
          "rawText": "点击新增按钮",
          "screenshot": false
        },
        {
          "id": "S2",
          "action": "fill",
          "targetAlias": "用户名输入框",
          "value": "test_user_{{timestamp}}",
          "rawText": "填写用户名",
          "screenshot": false
        },
        {
          "id": "S3",
          "action": "assert",
          "rawText": "验证用户新增成功",
          "assertions": [
            {
              "type": "ui",
              "targetAlias": "页面提示",
              "operator": "contains",
              "expected": "新增成功"
            },
            {
              "type": "api",
              "requestAlias": "queryUser",
              "path": "$.data[0].status",
              "operator": "equals",
              "expected": "enabled"
            }
          ],
          "screenshot": "on_assertion"
        }
      ],
      "cleanup": [
        {
          "type": "api",
          "name": "删除测试用户",
          "endpoint": "/api/users/{{userId}}",
          "method": "DELETE"
        }
      ]
    }
  ]
}
```

## 风险与应对

- Markdown 格式差异可能导致抽取错误。应对方式：先使用确定性解析，记录抽取置信度，只在字段不完整或有歧义时使用 LLM 兜底。
- 元素匹配可能存在歧义。应对方式：建立源码和运行时元素索引，对候选元素排序，缓存成功映射，低置信度时标记为需要人工确认。
- LLM 直接执行浏览器可能带来不可重复和不可解释风险。应对方式：默认只作为兜底执行模式，限制其只能调用受控 Playwright 动作，并把每次动作、置信度、截图和结果写入报告。
- token 注入方式可能因系统实现不同而变化。应对方式：将 header 名称、存储类型和存储 key 做成可配置项。
- UI 造数较慢且容易受页面变化影响。应对方式：优先使用 API 或数据库造数，同时保留 UI 造数能力。
- 如果每一步都截图，报告体积会快速变大。应对方式：默认只采集关键截图。

## 验收标准

- 一个包含多个用例的 Markdown 文件可以解析成标准 JSON。
- 用例可以调用 `/simple-user-center-server/userCenter/login` 登录，并从 `data.token` 读取 token。
- 切换角色时使用目标账号密码重复登录流程。
- 类似“点击新增按钮”的步骤可以通过源码、运行时页面数据，或两者结合解析成 Playwright locator。
- 当规则执行和 locator 识别无法覆盖时，LLM 可以通过受控 Playwright 动作直接执行浏览器操作，并在报告中留下动作记录和证据。
- 前置条件支持 API、数据库、UI 三种执行策略。
- UI 和 API 断言都能记录预期结果和实际结果。
- 成功和失败用例都能在 HTML 报告中展示关键截图。
- 失败用例包含错误详情、失败截图和 Playwright trace 引用。
- HTML 报告可以作为本地静态文件打开。
