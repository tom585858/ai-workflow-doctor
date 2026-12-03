# AI Workflow Doctor V2.0 · AI 工作流医生

给 AI 一套可复用的工作流程，从梳理需求到交付前自查，再到给出下一次可直接使用的提示词。适合遇到这些问题时使用：AI 理解错需求、交付时漏掉要求，或生成结果后需要你反复检查和返工。

[快速安装](#快速安装) · [使用示例](#使用示例) · [查看技能文件](./SKILL.md)

## 四大核心能力

| 能力 | 它会做什么 |
| --- | --- |
| 提示词诊断 | 检查目标、背景、约束和验收标准，找出缺失信息与冲突指令。 |
| 任务规划与执行 | 简单任务直接做，复杂任务拆开做。只有关键缺口会明显影响结果时才追问。 |
| 双重质量检查 | 先逐项对照原始要求，再从实际使用者的角度检查准确性、逻辑和可用性。发现问题尽量先修正，无法核实的内容如实说明。 |
| 主动复盘 | 说明偏差出在哪里，给出下次可复用的提示词。原指令已经足够清楚时，复盘可以很短。 |

适用于文案与内容运营、图片和视频制作、Excel 数据分析、工作报告与 PPT、代码开发与自动化。具体的生成、执行和验证能力取决于你使用的 AI 工具及其权限。

## 使用示例

把下面这句话发给已安装该技能的 AI：

> 使用 ai-workflow-doctor，把我贴出的销售周报改成一份给管理层看的摘要。先写三条关键结论，控制在 300 字以内，保留原始数字。交付前核对数字和字数，最后给我一版下周可以复用的提示词。
>
> 周报原文：[粘贴周报]

预期交付包括一份管理层摘要、一段简短的核对结果，以及一条可复用的提示词。若原文缺少某个指标，审核时会说明缺少什么，方便你决定是否补充资料。

## 快速安装

1. 在仓库首页点击 **Code → Download ZIP**，解压后把仓库文件夹命名为 `ai-workflow-doctor`。
2. 按使用范围，将整个文件夹放进下表中的目录。确保文件夹内可以直接找到 `SKILL.md`。

   | 使用范围 | 技能文件夹位置 |
   | --- | --- |
   | Windows 个人目录，适用于 Codex 和 GitHub Copilot CLI | `%USERPROFILE%\.agents\skills\ai-workflow-doctor` |
   | macOS / Linux 个人目录，适用于 Codex 和 GitHub Copilot CLI | `~/.agents/skills/ai-workflow-doctor/` |
   | 仅在当前项目使用 | `<项目根目录>/.agents/skills/ai-workflow-doctor/` |

3. 新开会话，说「使用 ai-workflow-doctor 帮我检查这条提示词」。在 GitHub Copilot 桌面版可到 **Customize → Skills** 确认技能是否出现。正在运行的 Copilot CLI 可以先执行 `/skills reload`，再用 `/skills get ai-workflow-doctor` 确认。

不同客户端支持的目录和调用方式可能有差异。可参考 [Copilot CLI 技能指南](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)和 [Copilot 桌面版自定义指南](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/github-copilot-app/customize-github-copilot-app)。工具支持自定义指令时，也可以按需导入 [SKILL.md](./SKILL.md) 的内容。

## 版本记录

### 2.0.0

- 当前仓库中的中文版本，包含提示词诊断、任务规划与执行、双重质检和交付复盘。
- 提供文案、图片、视频、数据、报告、代码与自动化的专项检查项。简单任务可用简短复盘。

## 反馈与贡献

- **报告问题或建议**。请到 [Issues](https://github.com/tom585858/ai-workflow-doctor/issues) 说明你用的客户端、任务场景、预期结果和实际结果。能附上一份去除隐私信息的提示词或输出片段，更容易复现。
- **贡献改进**。欢迎 Fork 仓库并提交 Pull Request，说明改动针对什么场景，以及你是怎么验证的。可复现的使用示例、安装说明修正和专项检查规则都欢迎。
