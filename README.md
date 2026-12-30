# UI 视觉审查与优化

一套面向网页、应用和小程序的 UI 视觉审查规则，不限定技术框架或工具。25 条原创设计建议整理为六类检查清单，涵盖圆角、留白、布局、信息层级、装饰和产品讲尺度。用户明确要求、现有规范、品牌和无障碍需求优先于清单。

## 使用

查看 [SKILL.md](SKILL.md) 中的触发条件、工作流程和完整检查清单。可将其作为审查指引提供给使用的 AI 工具，或按该工具的 Skill 格式导入；不同工具的自动加载方式需按各自文档配置，本项目尚未逐一验证。

在 Codex 中，可将本仓库内容放入 `$CODEX_HOME/skills/ui-visual-review/`；未设置 `CODEX_HOME` 时使用 `~/.codex/skills/ui-visual-review/`，并保留文件结构。新会话中可通过 `$ui-visual-review` 显式调用。

示例：检查设置页截图，按影响大小列出问题和修改建议；或优化详情页的圆角、间距和数字层级，沿用现有品牌规范。

## 文件

- [SKILL.md](SKILL.md)：规则、工作流程与检查清单。
- [agents/openai.yaml](agents/openai.yaml)：Codex 界面显示信息。
- [SOURCE_AND_LICENSE.md](SOURCE_AND_LICENSE.md)：原创来源与许可说明。
- [LICENSE](LICENSE)：MIT 许可证。

本项目仅包含文本文件，无额外软件依赖。尚未完成真实 UI 调用测试。
