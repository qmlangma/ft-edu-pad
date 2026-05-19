# FtPad-design

`FtPad-design` 是一个面向 Codex / AI 开发 Agent 的 UI 设计规范 skill，用于从现有产品中提炼可执行的 UI 约束，并产出可复用的设计系统文档。

它适合用于：

- 从当前产品界面提炼 UI 规范。
- 生成完整设计 token，而不只是颜色。
- 定义组件契约、页面模式和治理规则。
- 为 AI 开发生成明确的设计约束。
- 审查页面是否偏离既有设计系统。
- 为 Web、iOS/iPadOS、Android、桌面端或跨平台项目建立设计到代码的交付说明。

## 目录结构

```text
skills/
└── ftpad-design/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        ├── token-system.md
        ├── component-contracts.md
        ├── page-patterns.md
        ├── governance.md
        └── output-template.md
```

## 安装方式

在 Codex 中可以让 Agent 从 GitHub 安装：

```text
安装 GitHub 仓库 qmlangma/ft-edu-pad 里的 skills/ftpad-design skill
```

也可以使用 skill installer 脚本安装：

```bash
python scripts/install-skill-from-github.py --repo qmlangma/ft-edu-pad --path skills/ftpad-design
```

安装后重启 Codex，让新 skill 生效。

## 使用方式

在 Codex 中显式调用：

```text
使用 $ftpad-design，根据当前项目的首页和 UI 文档，生成一份可指导开发和 AI 开发的设计规范。
```

也可以用于审查或补全文档：

```text
使用 $ftpad-design，检查当前项目的 UI token、组件契约和页面模式是否完整，并补齐缺失的规范。
```

```text
使用 $ftpad-design，把现有 UI 规范提炼成可跨项目复用的设计系统文档。
```

## Skill 内容

- `SKILL.md`：主工作流，说明如何检查产品、识别事实来源、选择页面模式、加载参考文档并交付规范。
- `references/token-system.md`：完整 token 架构，覆盖颜色、字体、间距、尺寸、圆角、描边、阴影、透明度、层级、动效、断点和密度。
- `references/component-contracts.md`：组件分层、状态、变体、组件准入和复用规则。
- `references/page-patterns.md`：App Shell、Dashboard、Master-Detail、Data Table、Form / Modal 等页面模式。
- `references/governance.md`：AI 开发约束、PR gate、变更控制和过期文档处理。
- `references/output-template.md`：生成项目 UI 设计规范时可使用的文档模板。

## 设计原则

- 先读现有产品，再写规则。
- 当前可运行 UI 优先于过期设计笔记。
- 项目已有 token 和组件优先于新风格。
- 组件、页面和治理约束必须可执行、可审查。
- 技术标识保留英文，说明文档使用中文，便于开发和 AI 精确引用。
