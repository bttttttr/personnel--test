# CLAUDE.md — 性格及职业能力测试网页

## 项目概述

为高中生与高考毕业生打造的性格及职业能力测评工具，单 HTML 文件，帮助选专业和职业规划。

## 标准文件路径

| 文件 | 路径 | 说明 |
|------|------|------|
| 开发需求 | [docs/requirements.md](docs/requirements.md) | 功能与非功能需求 |
| 技术规范 | [docs/tech-spec.md](docs/tech-spec.md) | 技术栈、CDN依赖、计分规则 |
| 设计规范 | [docs/design-spec.md](docs/design-spec.md) | 色彩、字体、布局、响应式 |
| 执行步骤 | [docs/execution-steps.md](docs/execution-steps.md) | 分阶段执行清单 |

## 工作说明

### 开发流程
1. **每次开始工作前**：检查 [docs/execution-steps.md](docs/execution-steps.md)，明确当前阶段
2. **每完成一个阶段或重要步骤**：更新 `devlog/YYYY-MM-DD.md` 开发日志
3. **修改代码前**：先 Review [docs/tech-spec.md](docs/tech-spec.md) 和 [docs/design-spec.md](docs/design-spec.md)，确保遵循规范
4. **稳扎稳打**：每次只推进一个子任务，确认无误后再进入下一步

### 开发原则
- 不一次写太多代码，逐步构建、逐个验证
- 所有 CSS 变量统一管理，使用设计规范中的色值
- JavaScript 使用 ES6+ 语法，保持函数职责单一
- 在每个阶段完成后进行功能验证
- 保持代码注释清晰，关键逻辑添加中文注释

### 关键约束
- 单文件 `index.html`，所有 CSS/JS 内联
- CDN 依赖：Chart.js、html2canvas、jsPDF
- 题库 80 题（MBTI 40 + 霍兰德 40），题目需贴合中国学生生活
- 主题色 `#5B9BD5` 淡蓝，最大内容宽度 800px

### 开发日志规范
- 文件名：`devlog/YYYY-MM-DD.md`
- 内容：完成事项 + 待办事项 + 遇到的问题 + 下一步计划
