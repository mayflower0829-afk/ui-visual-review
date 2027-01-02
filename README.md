# UI 视觉审查与优化

适用于网页、应用和小程序。日常优化直接使用 [SKILL.md](SKILL.md)，全面走查时再看[六类 25 条设计建议](references/checklist.md)。

## 五套方法如何配合

入口文件已整合五套方法，使用时无需另装技能或联网查询组件库。

| 参考 | 提炼到日常工作中的做法 |
|---|---|
| Oil UI | 从用户的首个任务决定画面主次，按需比较有实质区别的布局。 |
| UI UX Pro Max | 检查文字对比度、触控面积、键盘焦点、窄屏和表单反馈。 |
| LeiBox | 按用途选择局部交互，优先适配现有组件，避免为装饰引入整套依赖。 |
| Stageshow | 让动作与结果相连。只强调变化，给人留出读数和继续操作的时间。 |
| LSF Website Design | 在同一状态查看真实画面和操作过程，定位遮挡、焦点丢失与布局跳动。 |

## 在 Codex 中使用

将仓库文件放入 `$CODEX_HOME/skills/ui-visual-review/`，未设置 `CODEX_HOME` 时使用 `~/.codex/skills/ui-visual-review/`。保留 `agents/` 和 `references/` 目录，在新会话中用 `$ui-visual-review` 调用。

- `用 $ui-visual-review 只看这张截图，指出最影响首次使用的问题。`
- `用 $ui-visual-review 优化当前页面，修复窄屏重叠和按钮跳动，保留现有功能。`

本技能仅含文本文件。实际界面验证需要可运行的项目和相应的测试环境。

[界面元数据](agents/openai.yaml) · [来源说明](SOURCE_AND_LICENSE.md) · [MIT 许可证](LICENSE)
