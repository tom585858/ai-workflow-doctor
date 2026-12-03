# AI Workflow Doctor V2.0

这是一个通用 Agent Skill，核心文件为 `SKILL.md`。

## 安装到 Codex（全局）
将整个 `ai-workflow-doctor` 文件夹复制到：
- Windows: `%USERPROFILE%\\.agents\\skills\\ai-workflow-doctor\\`
- macOS/Linux: `~/.agents/skills/ai-workflow-doctor/`

确保最终路径下直接存在 `SKILL.md`。

## 安装到项目（仅当前项目）
将整个文件夹复制到项目根目录：
`.agents/skills/ai-workflow-doctor/`

## 使用
在支持 Agent Skills 的工具中，要求代理使用 `ai-workflow-doctor` Skill。
若工具不支持自动发现 Skill，可将 `SKILL.md` 内容作为项目规则或系统指令导入。

注意：Skill 文件只提供工作规范；不同工具的自动发现路径和启用方式可能不同。
