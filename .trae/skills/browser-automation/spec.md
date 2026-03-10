# Browser Automation Skill Specification

## 1. 概述

### 1.1 目标
为 OpenClaw 创建一个浏览器自动化操作 Skill，支持通过配置文件定义自动化操作流程，实现网页交互、数据提取、表单填写等自动化任务。

### 1.2 范围
- 支持多种浏览器操作动作
- 支持 YAML/JSON 格式的动作配置
- 支持变量替换和环境变量
- 支持错误处理和重试机制
- 支持数据提取和截图

## 2. 功能需求

### 2.1 核心功能

#### 2.1.1 导航操作
| 动作类型 | 描述 | 参数 |
|---------|------|------|
| `navigate` | 导航到指定 URL | `url`: 目标地址 |
| `back` | 浏览器后退 | 无 |
| `forward` | 浏览器前进 | 无 |
| `refresh` | 刷新页面 | 无 |

#### 2.1.2 交互操作
| 动作类型 | 描述 | 参数 |
|---------|------|------|
| `click` | 点击元素 | `selector`: CSS选择器/XPath |
| `type` | 输入文本 | `selector`, `value`: 输入内容 |
| `select` | 选择下拉选项 | `selector`, `value`: 选项值 |
| `hover` | 悬停元素 | `selector` |
| `scroll` | 滚动页面/元素 | `selector` (可选), `direction`: 方向 |

#### 2.1.3 等待操作
| 动作类型 | 描述 | 参数 |
|---------|------|------|
| `wait` | 等待指定时间 | `duration`: 毫秒数 |
| `wait_for_selector` | 等待元素出现 | `selector`, `timeout` (可选) |
| `wait_for_navigation` | 等待页面导航完成 | `timeout` (可选) |

#### 2.1.4 数据操作
| 动作类型 | 描述 | 参数 |
|---------|------|------|
| `extract` | 提取页面数据 | `selector`, `fields`: 字段映射 |
| `screenshot` | 截取屏幕截图 | `filename`, `fullPage` (可选) |
| `pdf` | 生成 PDF | `filename`, `format` (可选) |

#### 2.1.5 高级操作
| 动作类型 | 描述 | 参数 |
|---------|------|------|
| `execute_script` | 执行 JavaScript | `script`: JS 代码 |
| `evaluate` | 执行并返回结果 | `expression`: JS 表达式 |
| `frame` | 切换到 iframe | `selector` |

### 2.2 配置格式

#### 2.2.1 YAML 格式
```yaml
name: "workflow-name"
description: "Workflow description"
browser:
  headless: true
  timeout: 30000
actions:
  - type: navigate
    url: "https://example.com"
  - type: wait_for_selector
    selector: "#content"
  - type: extract
    selector: ".item"
    multiple: true
    fields:
      title: "h2"
      link: "a@href"
```

#### 2.2.2 JSON 格式
```json
{
  "name": "workflow-name",
  "description": "Workflow description",
  "browser": {
    "headless": true,
    "timeout": 30000
  },
  "actions": [
    {
      "type": "navigate",
      "url": "https://example.com"
    }
  ]
}
```

### 2.3 变量系统

#### 2.3.1 环境变量
- 语法: `${ENV_VAR}`
- 示例: `${LOGIN_EMAIL}`, `${API_KEY}`

#### 2.3.2 配置变量
- 语法: `{{config.key}}`
- 示例: `{{config.baseUrl}}`, `{{config.credentials.username}}`

#### 2.3.3 运行时变量
- 语法: `$var{variableName}`
- 用于存储和引用前序动作的结果

### 2.4 错误处理

每个动作支持以下错误处理参数：
- `retry`: 重试次数 (默认: 0)
- `timeout`: 超时时间毫秒 (默认: 30000)
- `on_error`: 错误策略
  - `stop`: 停止执行 (默认)
  - `continue`: 继续执行
  - `skip`: 跳过当前动作

### 2.5 输出格式

```json
{
  "status": "success|failure",
  "startTime": "2026-03-10T10:00:00Z",
  "endTime": "2026-03-10T10:00:05Z",
  "duration": 5000,
  "actions": [
    {
      "type": "navigate",
      "status": "success",
      "duration": 1000
    }
  ],
  "data": {
    // 提取的数据
  },
  "screenshots": [
    "screenshot1.png"
  ],
  "errors": []
}
```

## 3. 非功能需求

### 3.1 性能
- 单个动作执行超时: 默认 30 秒
- 支持并发执行独立动作
- 内存占用: < 500MB

### 3.2 可靠性
- 支持动作级别的重试
- 支持断点续执行
- 详细的日志记录

### 3.3 兼容性
- 支持 Chromium、Firefox、WebKit
- 支持 Linux、macOS、Windows
- 支持 Node.js 18+

## 4. 技术架构

### 4.1 技术栈
- 运行时: Node.js
- 浏览器引擎: Playwright
- 配置解析: js-yaml / JSON
- 日志: winston / pino

### 4.2 模块设计

```
browser-automation/
├── src/
│   ├── index.ts           # 入口文件
│   ├── executor.ts        # 动作执行器
│   ├── parser.ts          # 配置解析器
│   ├── actions/           # 动作实现
│   │   ├── navigate.ts
│   │   ├── click.ts
│   │   ├── type.ts
│   │   └── ...
│   ├── utils/             # 工具函数
│   │   ├── selector.ts
│   │   ├── variable.ts
│   │   └── logger.ts
│   └── types.ts           # 类型定义
├── tests/
├── examples/
└── package.json
```

### 4.3 API 设计

```typescript
interface BrowserAutomationConfig {
  name: string;
  description?: string;
  browser?: BrowserOptions;
  actions: Action[];
}

interface Action {
  type: string;
  selector?: string;
  value?: string | number;
  options?: Record<string, any>;
  retry?: number;
  timeout?: number;
  on_error?: 'stop' | 'continue' | 'skip';
}

interface ExecutionResult {
  status: 'success' | 'failure';
  startTime: Date;
  endTime: Date;
  duration: number;
  actions: ActionResult[];
  data?: any;
  screenshots?: string[];
  errors: Error[];
}

async function execute(config: BrowserAutomationConfig): Promise<ExecutionResult>;
```

## 5. 使用场景

### 5.1 网页数据抓取
自动化访问网页并提取结构化数据。

### 5.2 表单自动填写
自动填写和提交网页表单。

### 5.3 UI 自动化测试
执行 UI 测试流程并生成报告。

### 5.4 定时任务
定时执行浏览器操作任务。

### 5.5 工作流自动化
集成到更大的自动化工作流中。

## 6. 扩展性

### 6.1 自定义动作
支持注册自定义动作处理器。

### 6.2 插件系统
支持插件扩展功能。

### 6.3 钩子函数
支持动作执行前后的钩子函数。
