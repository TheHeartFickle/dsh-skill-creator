# DSH Skill Creator

用于创建、评测和改进 DSH skill 的项目，同时以 DSH 插件形式分发。

## 功能

- 提供一个开箱即用的 DSH skill（`dsh-skill-creator/`），覆盖从访谈、起草、评测、评审到迭代改进的完整流程。
- 内置纯 Node.js 的 CLI 工具（`validate` / `benchmark` / `review`），零第三方依赖。
- 通过本地 Web viewer 查看评测输出、量化结果并收集反馈。
- 已封装为 DSH 插件：`@the-heart-fickle/dsh-skill-creator`，安装后自动注册 `dsh-skill-creator` skill。

## 安装

```sh
dsh plugin --profile web add @the-heart-fickle/dsh-skill-creator@latest
```

本地开发时直接安装链接目录（`package.json` 里会写入 `link:` 依赖并登记到 `dsh.profile.bundles`）：

```sh
dsh plugin --profile web add D:/Project/DeepSeek-Harness/dsh-skill-creator
```

插件通过 `package.json` 的 `dsh.bundle.patch` 声明配置层；`cordis.patch.yml` 插入的插件行会挂载内置的 skill 提供方。

## 版本兼容

- 支持 DSH `0.2.0-rc.1` 至 `0.3.x`，由 `package.json` 的 `engines.dsh`（`>=0.2.0-rc.1 <0.4.0`）声明。
- 依赖宿主提供的 `@deepseek-ai/dsh-skill`（`>=0.2.0-rc.1 <0.4.0`）与 `@deepseek-ai/cordis`（`>=4.2.0-alpha.1 <4.3.0`）；`dsh-skill` 的 `SkillProvider` 接口在 0.2.x 与 0.3.0-rc.1 之间保持兼容。

## 0.3.0 适配说明

- 删除 `./invariant` 配套与 `@deepseek-ai/dsh-invariants` 依赖：该服务从 DSH 0.2.0-rc.2 起已被官方移除。
- 删除 `dsh.plugin.json` 与旧 registry 打包脚本：官方 CLI 自 0.2 起已无 `dsh registry` 命令，插件分发只依赖 `package.json` 的 `dsh.bundle.patch`。

## 磁盘写入说明

- **不会写入 skill 安装目录**：插件不会在 `.dsh/skills`、`.agents/skills` 或任何 skill 安装位置保存/修改文件。
- **使用 skill 创建/评测/评审时**：只会在你指定的工作区或系统临时目录产生实际项目文件，例如：
  - 新 skill 草稿：`SKILL.md`、`evals/`、`references/`、`agents/` 等
  - 评测 workspace：`iteration-N/`、`eval-*/with_skill/outputs/`、`grading.json`、`execution.json`
  - benchmark 结果：`benchmark.json`、`benchmark.md`
  - 评审反馈：`feedback.json`
- 如果系统临时目录不可写，会回退到工作区 `.dsh-skill-creator-tmp/` 存放临时数据。

## 现状

- 当前包含 **1 个 skill**：`dsh-skill-creator`，已可用。
- skill 使用方式见 [`dsh-skill-creator/SKILL.md`](dsh-skill-creator/SKILL.md)。
- CLI 脚本位于 `dsh-skill-creator/scripts/`。
- 测试：根目录和 `dsh-skill-creator/scripts/` 共 **27 个** `node --test` 用例全部通过。

## 未来计划

- 将插件发布到 npm，支持 `dsh plugin add` 一键安装。
- 后续可扩展更多 skill 开发相关能力，但会保持 CLI 零依赖和轻量维护。
