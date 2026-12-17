# Codex Skills Backup

这是一份 Codex Skill 与插件安装快照。

- [inventory.json](inventory.json) 列出用户级 Skill、已缓存插件、缓存版本和配置中明确记录的启用状态。启用状态为 null 表示未找到显式配置。
- [sources.json](sources.json) 记录随附源码的上游仓库、固定提交、许可证路径和 Skill 名称。
- [codex-skills-sources.zip](codex-skills-sources.zip) 收录可核对上游许可证的 Skill 源码，保留各上游许可证。解压后可按需将含 SKILL.md 的目录复制到 Codex 用户 Skill 目录，或用上游固定提交重新安装。
- [SHA256SUMS.txt](SHA256SUMS.txt) 可用于验证源码压缩包和安装清单。

公开备份采用已校验的上游文件。插件通过安装清单从原渠道恢复。许可证未核实的本机 Skill、插件缓存、本机适配及账号配置由本机备份单独保存。

## 上游来源

- [Matt Pocock 的 Skills](https://github.com/mattpocock/skills)
- [Cursor 插件中的 pstack](https://github.com/cursor/plugins/tree/main/pstack)
- [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
- [Anthropic Webapp Testing](https://github.com/anthropics/skills/tree/main/skills/webapp-testing)
- [Vercel Web Design Guidelines](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines)
- [Superpowers](https://github.com/obra/superpowers)

## Windows 11

新增 Microsoft WinApp CLI 的 8 个 Skill，覆盖 WinUI 设计、项目搭建、开发循环、XAML 调试、故障排查与桌面 UI 测试。需要执行 winapp 命令时，按官方文档安装 WinApp CLI。

- [微软官方仓库](https://github.com/microsoft/winappcli)
- [WinApp CLI 文档](https://learn.microsoft.com/windows/apps/dev-tools/winapp-cli/)
