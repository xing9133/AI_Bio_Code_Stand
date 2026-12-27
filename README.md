# AI_Bio_Code_Stand

生物医学科研分析与可视化代码规范（Biomedical Research Code Standard V1.1）。

本仓库保存两份内容一致、详略不同的 **AGENTS.md**，便于 AI 代码助手和自研 AI 科研软件遵循面向生物医学科研人员的开发规则。

| 版本 | 文件 | 字符数 | 适用场景 |
| --- | --- | ---: | --- |
| 完整版 | [AGENTS.md](AGENTS.md) | 3,573 | Codex 项目根目录、科研分析仓库、完整项目规则 |
| 精简版 | [compact/AGENTS.md](compact/AGENTS.md) | 1,957 | 4000 字符以内的 Memory、System Prompt、DeepSeek 等 |

## 核心原则

- **科研人员优先**：采用中文注释、线性分章节、可逐段运行和手动修改参数的 Research Scripts，而非过度工程化的脚本。
- **成熟方法优先**：参考论文作者公开代码、官方教程及获授权的用户参考资料；不擅自复制或公开付费代码。
- **节约资源**：默认普通 CPU 电脑，不在每一步保存大型中间文件，合理使用必要检查点，保持稀疏矩阵、避免大型对象重复复制。
- **统计与绘图真实可靠**：不制造显著性和趋势，区分真实、模拟、内部测试及独立验证。优先独立输出 PDF、PNG。
- **真实验收**：真实公开数据运行、数值检查、图形视觉检查与未验证项记录。

## 如何使用

1. **Codex / GitHub 项目**：将根目录的 [完整版 AGENTS.md](AGENTS.md) 复制到目标科研仓库根目录，令它约束该项目下的 AI 代码任务。
2. **全局 Codex**：将完整版复制到本机 `~/.codex/AGENTS.md`（Windows 可用 `%USERPROFILE%\.codex\AGENTS.md`），并依据所用 Codex 版本检查加载方式。
3. **DeepSeek / 自研软件 / Memory**：复制 [精简版](compact/AGENTS.md) 全文至 System Prompt 或 Memory 配置。
4. **不同项目**：本仓库是**规范模板仓库**，仅将规范放在本仓库不会自动约束其他仓库；应复制到目标项目或在 AI 工具配置中明确引用。

**注意**：精简版按 Unicode 字符计算为 1,957 字符，但 UTF-8 文件有 5,025 字节。如果平台限制的是字节数或 token 数，请按平台实际规则再次核对。两份文件均为 UTF-8 Markdown。
