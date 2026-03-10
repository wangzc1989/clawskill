# Browser Automation Skill - 任务分解

## 阶段 1: 项目初始化

### 任务 1.1: 创建项目结构
- [ ] 创建项目目录结构
- [ ] 初始化 package.json
- [ ] 配置 TypeScript
- [ ] 配置 ESLint 和 Prettier
- [ ] 创建 .gitignore

### 任务 1.2: 安装依赖
- [ ] 安装 Playwright
- [ ] 安装 js-yaml
- [ ] 安装开发依赖 (typescript, @types/node, etc.)

## 阶段 2: 核心类型定义

### 任务 2.1: 定义类型接口
- [ ] 创建 [types.ts](file:///home/zhicwang/code/clawskill/.trae/skills/browser-automation/types.ts)
- [ ] 定义 Action 接口
- [ ] 定义 BrowserAutomationConfig 接口
- [ ] 定义 ExecutionResult 接口
- [ ] 定义 ActionResult 接口

## 阶段 3: 配置解析器

### 任务 3.1: 实现配置解析
- [ ] 创建 [parser.ts](file:///home/zhicwang/code/clawskill/.trae/skills/browser-automation/parser.ts)
- [ ] 实现 YAML 解析
- [ ] 实现 JSON 解析
- [ ] 实现配置验证
- [ ] 实现变量替换功能

### 任务 3.2: 变量系统
- [ ] 实现环境变量替换 `${VAR}`
- [ ] 实现配置变量替换 `{{config.key}}`
- [ ] 实现运行时变量 `$var{name}`

## 阶段 4: 动作执行器

### 任务 4.1: 核心执行器
- [ ] 创建 [executor.ts](file:///home/zhicwang/code/clawskill/.trae/skills/browser-automation/executor.ts)
- [ ] 实现浏览器初始化
- [ ] 实现动作队列执行
- [ ] 实现错误处理机制
- [ ] 实现重试逻辑

### 任务 4.2: 导航动作
- [ ] 实现 `navigate` 动作
- [ ] 实现 `back` 动作
- [ ] 实现 `forward` 动作
- [ ] 实现 `refresh` 动作

### 任务 4.3: 交互动作
- [ ] 实现 `click` 动作
- [ ] 实现 `type` 动作
- [ ] 实现 `select` 动作
- [ ] 实现 `hover` 动作
- [ ] 实现 `scroll` 动作

### 任务 4.4: 等待动作
- [ ] 实现 `wait` 动作
- [ ] 实现 `wait_for_selector` 动作
- [ ] 实现 `wait_for_navigation` 动作

### 任务 4.5: 数据动作
- [ ] 实现 `extract` 动作
- [ ] 实现 `screenshot` 动作
- [ ] 实现 `pdf` 动作

### 任务 4.6: 高级动作
- [ ] 实现 `execute_script` 动作
- [ ] 实现 `evaluate` 动作
- [ ] 实现 `frame` 动作

## 阶段 5: 工具函数

### 任务 5.1: 选择器工具
- [ ] 创建 [utils/selector.ts](file:///home/zhicwang/code/clawskill/.trae/skills/browser-automation/utils/selector.ts)
- [ ] 实现 CSS 选择器解析
- [ ] 实现 XPath 支持
- [ ] 实现元素查找

### 任务 5.2: 日志工具
- [ ] 创建 [utils/logger.ts](file:///home/zhicwang/code/clawskill/.trae/skills/browser-automation/utils/logger.ts)
- [ ] 配置日志级别
- [ ] 实现结构化日志
- [ ] 实现执行日志记录

### 任务 5.3: 变量工具
- [ ] 创建 [utils/variable.ts](file:///home/zhicwang/code/clawskill/.trae/skills/browser-automation/utils/variable.ts)
- [ ] 实现变量解析
- [ ] 实现变量存储

## 阶段 6: 入口和 API

### 任务 6.1: 主入口
- [ ] 创建 [index.ts](file:///home/zhicwang/code/clawskill/.trae/skills/browser-automation/index.ts)
- [ ] 导出主要 API
- [ ] 导出类型定义

### 任务 6.2: CLI 支持
- [ ] 实现命令行接口
- [ ] 支持配置文件路径参数
- [ ] 支持输出格式选项

## 阶段 7: 测试

### 任务 7.1: 单元测试
- [ ] 配置 Jest/Vitest
- [ ] 编写 parser 测试
- [ ] 编写 executor 测试
- [ ] 编写 actions 测试

### 任务 7.2: 集成测试
- [ ] 编写端到端测试
- [ ] 测试登录流程
- [ ] 测试数据提取
- [ ] 测试错误处理

## 阶段 8: 文档和示例

### 任务 8.1: 文档
- [ ] 编写 API 文档
- [ ] 编写配置指南
- [ ] 编写动作参考

### 任务 8.2: 示例
- [ ] 创建登录自动化示例
- [ ] 创建数据抓取示例
- [ ] 创建表单填写示例
- [ ] 创建 UI 测试示例

## 阶段 9: 发布

### 任务 9.1: 打包
- [ ] 配置构建脚本
- [ ] 生成类型声明文件
- [ ] 打包为 npm 模块

### 任务 9.2: 发布
- [ ] 编写 README.md
- [ ] 发布到 npm
- [ ] 创建 Git tag

## 优先级说明

| 优先级 | 阶段 |
|--------|------|
| P0 (必须) | 阶段 1-4 |
| P1 (重要) | 阶段 5-6 |
| P2 (推荐) | 阶段 7-9 |

## 依赖关系

```
阶段 1 → 阶段 2 → 阶段 3 → 阶段 4
                  ↓
              阶段 5 → 阶段 6 → 阶段 7 → 阶段 8 → 阶段 9
```
