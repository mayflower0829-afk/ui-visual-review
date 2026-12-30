# UI 视觉审查与优化

这是一个本地 Codex Skill，用于网页、应用和小程序的 UI 走查及视觉改进。它把 25 条设计建议整理为六类检查清单，覆盖圆角、留白、布局、信息层级、装饰和产品辨识度。用户明确要求、现有品牌规范和无障碍需求优先于清单。

## 在 Codex 中使用

当前目录位于本机的 `~/.codex/skills/ui-visual-review/`。在 Codex 中输入 `$ui-visual-review` 可显式调用。提出 UI 走查或视觉优化任务时，Codex 也可根据 Skill 的描述自动选择。当前对话未显示新 Skill 时，可以在新对话中查找。

- `用 $ui-visual-review 检查这张设置页截图，按影响大小列出问题和修改建议。`
- `用 $ui-visual-review 优化当前详情页的圆角、间距和数字层级，沿用现有品牌规范。`

## 目录与复用

- [SKILL.md](SKILL.md) 包含触发条件、工作流程和完整检查清单。
- [agents/openai.yaml](agents/openai.yaml) 提供 Codex 界面显示信息。
- [SOURCE_AND_LICENSE.md](SOURCE_AND_LICENSE.md) 记录规则来源及待确认的许可事项。

在其他本地环境中，可将整个 `ui-visual-review` 文件夹放入该环境的 `$CODEX_HOME/skills/`，未设置 `CODEX_HOME` 时使用 `~/.codex/skills/`。保留文件夹名称和文件结构。Skill 本身只包含文本文件，无额外软件依赖。

## 发布状态

当前为本地整理稿。公开分发前，请先核实原始规则的来源、署名要求，以及原文和整理稿的分发授权。详见[来源与许可说明](SOURCE_AND_LICENSE.md)。
