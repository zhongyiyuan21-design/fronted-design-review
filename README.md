# Frontend Design Review

一个用于 AI Agent（Codex / ChatGPT / Claude 等）的前端设计审查 Skill：在新增或修改任意页面、组件、布局、样式或仪表盘时，强制统一设计系统与 Design Tokens，并通过真实浏览器渲染截图验证最终效果。

## 它解决什么问题

- 样式数值硬编码、令牌体系形同虚设
- 多页面视觉不统一、响应式断点混用
- 只跑了构建就宣称“完成”，没有实际渲染验证
- 移动端溢出、文字裁切、触控目标过小、焦点不可见等隐性缺陷

## 核心流程

1. **先读再改**：定位项目根目录，读取 `AGENTS.md`、`DESIGN.md` 与现有令牌；缺失时基于平台与用户需求建立基线，不覆盖已有设计系统。
2. **统一令牌**：所有间距、圆角、字号、颜色、焦点与响应式尺寸均使用语义化 Token 别名，拒绝临时数值、内联样式、任意工具类和局部重定义。
3. **可访问与响应式**：移动优先、对齐网格、足够触控目标（44px）、键盘焦点、对比度、安全区与用户字号。
4. **真实渲染取证**：启动应用，在 320 / 390 / 768 / 1024 / 1440 / 1920 px 等断点及关键交互状态下截图，结合自动化检查。
5. **人工视觉复查**：打开所有截图检查层级、留白、重排、裁切、对比度与交互，不把自动检查当作通过依据。
6. **溯源修复**：在源头修正问题，重复 lint → 渲染 → 复查，直至干净。
7. **如实报告**：输出实测路由、状态、视口、截图路径、修复项与未覆盖内容；无法渲染或被阻塞时报告 blocked，而非 passed。

## 仓库结构

```
frontend-design-review/
├── SKILL.md              # Skill 主指令
├── agents/openai.yaml    # Agent 界面与策略配置
├── assets/icon.svg       # 图标
└── scripts/design_check.py  # 令牌守卫 + 浏览器取证脚本
```

## 使用方式

将本目录放入 Agent 的 skills 目录（例如 `~/.agents/skills/frontend-design-review`），Agent 会在涉及前端页面或样式改动时自动加载，也可通过 `$frontend-design-review` 显式调用。

### 辅助脚本

```bash
# CSS 令牌守卫（需要项目根目录存在 design-tokens.css）
python scripts/design_check.py lint --root .

# 多断点截图 + 自动检查（依赖 playwright，可用 CHROMIUM_PATH 指定浏览器）
python scripts/design_check.py visual --url http://localhost:3000 --out design-audit
python scripts/design_check.py visual --url http://localhost:3000 --out design-audit --widths 320 390 768 1024 1440 1920
python scripts/design_check.py visual --url http://localhost:3000 --out design-audit --selector "#app" --text-zoom 200
```

`visual` 会在输出目录生成各断点截图和 `report.json`，检查横向溢出、触控目标尺寸、对齐偏差、堆叠间距、网格列数、文字裁切以及控制台/网络错误。可通过 `data-ds-target`、`data-ds-align`、`data-ds-gap`、`data-ds-grid` 属性声明断言目标。

## 已知限制

- `lint` 基于正则规则，不是 AST 解析器；SCSS/Less、CSS-in-JS、运行时样式和工具类尺寸需要额外配置对应框架的检查。
- 默认断点与令牌约定参考 Fluent 风格；已有设计系统应显式适配，而不是为通过脚本替换原有令牌。
- 自动化检查无法判断视觉层级与美感，必须配合截图人工复查。
- 脚本缺少 `design-tokens.css` 时会直接报错，属于预期行为。
