# 技术规范

## 技术栈

| 层级 | 技术 | 说明 |
|------|------|------|
| 结构 | HTML5 | 语义化标签 |
| 样式 | CSS3 | Flexbox + Grid，CSS变量管理主题色 |
| 逻辑 | Vanilla JavaScript (ES6+) | 无框架依赖 |
| 图表 | Chart.js v4 (CDN) | 雷达图渲染 |
| PDF | jsPDF + html2canvas (CDN) | 前端PDF生成 |

## CDN 依赖

```
Chart.js:      https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js
html2canvas:   https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js
jsPDF:         https://cdn.jsdelivr.net/npm/jspdf@2.5.1/dist/jspdf.umd.min.js
```

## 文件结构

```
/性格测试网页/
├── index.html          # 主应用（单文件）
├── CLAUDE.md           # AI 助手指引
├── devlog/             # 开发日志
│   └── YYYY-MM-DD.md
└── docs/               # 项目文档
    ├── requirements.md # 开发需求
    ├── tech-spec.md    # 技术规范
    ├── design-spec.md  # 设计规范
    └── execution-steps.md # 执行步骤
```

## 数据存储

- **localStorage**：暂存答题进度，防止刷新丢失
  - `quiz_progress`: { currentPage, answers: [...], userInfo: {...} }
- 无后端，无数据上传

## 浏览器兼容

- Chrome 90+
- Safari 15+
- Edge 90+
- 移动端微信内置浏览器

## 计分规则

### MBTI 计分
- 每题5级量表，得分 1-5 分
- 每维度10题，最高50分，最低10分
- 以25分为中点判断倾向方向
- 最终输出四字母类型（如 INTJ、ESFP）

### 霍兰德计分
- 每题5级量表，得分 1-5 分
- 每类型约6-7题
- 取最高三项为三字母代码（如 RIA、SEC）
- 六类型得分归一化为百分比用于雷达图

### 职业能力映射
- 基于 MBTI + 霍兰德 结果加权计算六大能力得分
- 逻辑推理：T维度 + I类型
- 语言表达：E维度 + A类型
- 创造力：N维度 + A类型
- 组织管理：J维度 + E类型 + C类型
- 人际交往：F维度 + S类型
- 动手实践：S维度 + R类型
