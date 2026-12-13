# K Superpowers

这是从 Superpowers 分叉后持续独立迭代的个人研发工作流。这里的 SDD 指规格驱动开发（Spec-Driven Development）。用约定的行为指导实现和验收，按风险选择测试时机与覆盖范围。

本仓库不面向上游贡献，也不使用上游 marketplace 发布链路。默认安装方式以 git 或本地路径为主。

## 快速了解

想先知道这套 Skills 实际会怎样帮你分析、设计、写代码、调试、Review 和交付，参见
[从用户角度看 K Superpowers：完整 Skill 总览](docs/skills-overview.zh.md)。

## 定制哲学

本 fork 用 Rust-inspired 工程哲学指导 agent 产出的代码设计；workflow 自身采用
独立的流程工程原则，两者不混为一谈。

代码产出哲学：优先使用目标语言的类型、接口和边界排除非法状态，只为静态系统
无法证明的核心语义保留少量测试。Rust 使用 enum/newtype/ownership 等机制；
TypeScript、Go 和动态语言按各自能力增加必要的运行时边界校验，不机械复制 Rust。

Workflow 工程原则：

- **固定边界，不固定路径**：明确目标、owner、权限、material decision 和成功证据；除真实外部协议外，不冻结 agent 的措辞、tool 顺序或局部判断。
- **交付速度是一等指标**：明确的小改动直接做。计划、任务委派、worktree 和独立审查按实际收益选用。
- **类型与回归保护**：优先用类型、接口和所有权排除非法状态。手工复现可以验收当前修复；对静态约束和已有自动检查拦不住的高代价回归，保留小而稳定的测试。
- **一个不变量一个 owner**：同一条政策只在一处完整定义，caller 只传播适用结果和边界，避免多副本漂移。
- **额外权限必须显式**：明确行为和范围的实现请求即可授权当前 scope 的文件编辑，无重要未决事项时不重复审批；commit、push、merge、PR、amend、force、discard 和外部写仍需单独授权。
- **零成本抽象**：高频注入的内容只留触发条件、不变量和决策点，流程细节放支撑文件按需加载，与 `.ai/memory/` 的渐进披露同构。

Skill 文本是给持续进化的智能体使用的行为指导，不以固定模型输出作为回归合同。
修改以真实使用反馈为输入，小步迭代并尽快回到实际使用。
共享工作区验收和审查包的 Git 行为可用 `bash tests/git-workflows.sh` 在临时仓库中复验。

## 当前定制重点

- `idiomatic-rust` 是本仓库独立维护的 Rust skill，用于日常实现、审查和语言相关诊断。规则可来自 Rust 官方文档、社区项目和实际工程经验。BeautifulRust 是首个持续跟踪的来源。[Rust skill](skills/idiomatic-rust/SKILL.md) · [实践来源与取舍](docs/upstreams/idiomatic-rust.md)

- `using-superpowers` 负责区分问答、设计和实现。需要计划时，可由主 Agent 分阶段执行，也可委派边界清晰的任务。默认在当前工作区交付未提交的改动。
- `brainstorming` 用于澄清尚未确定的设计。需要分阶段交付时再写清依赖和验收条件。计划可直接在对话中使用，需要交接或用户要求时再落盘。
- 人通过 spec 评审和维护行为约定，已有文档优先更新，默认随获准提交的实现交付。Agent 通过 plan 接手依赖、步骤和验证。可参见 [5.5.0 研发工作流设计](docs/superpowers/specs/2026-11-18-development-workflow-design.md)。
- `type-driven-verification`：采用类型优先、风险驱动验证，并单一拥有测试准入、核心代码与核心测试说明合同。测试优先覆盖稳定领域不变量和不同失败类型，合并等价排列、避免跨层重复与偶然实现耦合；保留的核心测试靠行为化命名和结构表达契约，只为非显然不变量、回归背景、特殊 fixture/顺序或关键断言后果补充说明。
- `reasoning-based-testing`：从业务预期出发，由不继承主会话的 Agent 沿固定源码的真实调用链发现遗漏、矛盾和错误行为，重点关注事件历史、状态转换、多条读写路径及乱序、超时、迁移、重试。可与运行验证配合，初轮隔离已有结论；问题核实后按授权修复并定向复核。目标是发现缺陷，是否保留单测另由测试准入决定。
- `subagent-driven-development` 默认交付未提交的改动。接口和输入已稳定、读写互不干扰的任务可以在同一工作区并行。主 Agent 统一检查范围、运行集成验证，只有获得授权才提交。独立构建、交付或撤回需要隔离时再用 worktree。
- 要求清理无用工作区时，Agent 优先释放大型闲置 worktree 占用的空间，保留分支和用户文件。参见 [5.8.0 工作区清理设计](docs/superpowers/specs/2026-12-13-worktree-cleanup-design.md)。
- `requesting-code-review` 默认由当前 Agent 审查代码。明确要求独立审查或变更失败代价高时，由独立 Reviewer 按同一套标准审查。修复后沿用原记录定向复核。参见 [5.7.0 代码审查设计](docs/superpowers/specs/2026-12-13-code-review-design.md)。
- `receiving-code-review`：普通反馈核实后按授权修改、验证和反馈，不因收到建议而新建 finding ledger 或 Closure；已有正式 Review 继承原生命周期，修复本身仍按独立 Review trigger 判断。
- `systematic-debugging`：优先建立 feedback loop，在拥有不变量的边界修复，额外防护只针对独立的剩余风险；无法复现的生产/外部问题允许证据化、带置信度诊断，无验证不声称 fixed，按信息增益而非固定次数停止。
- `CLAUDE.md`：保留项目核心原则和托管记忆入口；记忆操作规则统一维护在 `.ai/memory/policy.md`。
- `.ai/memory/`：记录本 fork 的长期决策、约定、坑点和术语。
- `docs/skills-overview.zh.md`：从用户角度介绍整套工作方式、各 Skill 分工和权限边界。

## OpenCode 安装

### Git 安装

在全局或项目级 `opencode.json` 中加入：

```json
{
  "plugin": ["k-superpowers@git+https://github.com/kirito41dd/k-superpowers.git"]
}
```

保存后重启 OpenCode。

验证方式：开启新会话后问：

```text
Tell me about your superpowers
```

### 本地开发安装

本地安装时，把下文的 `/path/to/k-superpowers` 替换为仓库根目录的绝对路径。

```json
{
  "plugin": ["file:///path/to/k-superpowers"]
}
```

也可以用普通路径，取决于 OpenCode 当前版本对 plugin path 的支持：

```json
{
  "plugin": ["/path/to/k-superpowers"]
}
```

保存后重启 OpenCode。运行中的 OpenCode 不会热加载插件和 skill 变更。

## OpenCode 更新

Git-backed plugin 可能被 OpenCode、Bun 或 lockfile/cache 固定到旧 commit。

如果更新没有生效：

1. 重启 OpenCode。
2. 清理 OpenCode package cache 或重新安装 plugin。
3. 如需固定版本，可在 git spec 后追加分支、tag 或 commit：

```json
{
  "plugin": ["k-superpowers@git+https://github.com/kirito41dd/k-superpowers.git#main"]
}
```

## Codex app 本地市场安装

Codex app 使用本仓库作为本地 marketplace。添加本地市场时填写仓库根目录：

```text
/path/to/k-superpowers
```

不要填写 `marketplace.json` 文件路径。Codex app 会读取：

```text
/path/to/k-superpowers/.agents/plugins/marketplace.json
```

当前 marketplace 暴露的插件是：

```text
k-superpowers@k-superpowers-dev
```

安装后可用 CLI 验证：

```bash
codex plugin list | grep k-superpowers
```

预期能看到：

```text
k-superpowers@k-superpowers-dev  installed, enabled  5.8.0
```

本地 marketplace 的结构是：

```text
.agents/plugins/marketplace.json
plugins/k-superpowers -> ..
.codex-plugin/plugin.json
skills/
```

修改仓库后，已安装插件仍可能使用旧缓存。版本不一致时，重新运行
`codex plugin add k-superpowers@k-superpowers-dev`，再重启应用并开启新会话。

如果 Codex app 显示市场已添加但列表为空，先重启 Codex app，再搜索 `k-superpowers` 或 `K Superpowers`。也可以直接运行：

```bash
codex plugin add k-superpowers@k-superpowers-dev
```

## Claude Code 本地市场安装

本仓库根目录同时是 Claude Code 的本地 marketplace（`.claude-plugin/marketplace.json`）。在 Claude Code 中执行：

```text
/plugin marketplace add /path/to/k-superpowers
/plugin install k-superpowers@k-superpowers-dev
```

注意：

- 如果装有官方 `superpowers` 插件，先卸载或禁用，避免两套 skills 同时注入、交叉引用解析到官方版本。
- 安装后 skill 命名空间为 `k-superpowers:<skill-name>`，与 Codex 侧命名一致。
- 本地 marketplace 指向当前 checkout，改动 skill 后新会话即生效，无需重新安装。

## 其它生态

本 fork 只维护三条安装链路：Claude Code 本地 marketplace、Codex app 本地 marketplace、OpenCode git/本地安装。Cursor、Gemini 等生态的 manifest 已移除；如果后续需要支持某个生态，再单独梳理对应发布方式和 manifest。

## 项目记忆

从 [记忆索引](.ai/memory/index.md) 按模块、路径和关键词定位完整条目；当前会话已读且未变更的索引可复用。

检索、有效性、写入授权和归档统一遵循 [操作规范](.ai/memory/policy.md)。默认任务结束时批量确认，用户明确要求记录的内容在授权范围内直接写入；条目使用稳定 ID、范围、来源和状态，历史内容保留。

## 参考

- 上游项目：<https://github.com/obra/superpowers>
- OpenCode 文档：<https://opencode.ai/docs/>
