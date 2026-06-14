# Maintainer Agent Playbooks for Hermes, OpenCode, and Linux

> 更新时间：2026-06-14
>
> 假设：
>
> - `Hermes` 指 Meta 的 JavaScript engine 项目：`facebook/hermes`
> - `OpenCode` 指 `opencode.ai` 对应的开源 agent 项目：`anomalyco/opencode`
> - `Linux` 指 upstream Linux kernel 和它的邮件补丁流

## 0. 这份手册解决什么问题

这份手册不是再设计一个新的 agent 平台，而是说明如何用现成工具，为三个不同类型的开源项目维护一套类似 claw-code 思路的系统：

- `Hermes`：GitHub PR 型、C++/JavaScript 引擎、需要编译和测试矩阵
- `OpenCode`：GitHub PR 型、agent 工具自身、需要更严格的自举和权限边界
- `Linux`：邮件和 patch series 型、强流程文化、不能按普通 GitHub PR 自动化照搬

核心目标：

- 低代码搭建维护闭环
- 用配置和现有工具优先
- 只在项目特定处补少量脚本
- 保留 maintainer 的最终判断权

## 1. 通用底座

三个项目的形态差异很大，但底座可以共用。

### 1.1 推荐工具组合

最小组合：

- `OpenCode`：负责 GitHub issue、PR、review comment、schedule 触发
- `GitHub Actions`：负责隔离执行、CI、权限控制
- `AGENTS.md`：项目级 agent 规则
- `opencode.json` 或 `opencode.jsonc`：引用额外规则、配置 agents、限制权限
- `CODEOWNERS`：模块 owner 和人工 review 路由
- `gh`：本地或 CI 中操作 issue、PR、label
- `git worktree`：本地长期任务隔离

增强组合：

- `oh-my-codex`：更像团队式 agent 控制面，适合多仓库和长期任务
- `clawhip`：事件和通知路由，适合把任务状态推送到 Discord、Slack 或其他频道
- `tmux`：长期本地任务恢复
- `Docker` / `devcontainer` / `Nix`：环境隔离
- `MCP servers`：把 GitHub、文档、CI、日志、搜索工具挂到 agent 上下文外部

### 1.2 通用任务角色

建议把 agent 工作拆成四类角色，而不是让一个 agent 从头做到尾：

- `triager`：判断 issue 是否清晰、是否可复现、是否适合 agent 处理
- `planner`：只读分析，输出修改计划、风险和验证命令
- `executor`：在独立分支或 worktree 中实现改动
- `reviewer`：检查 diff、测试结果、风险点和是否需要人工审批

OpenCode 里可以用内置的 `plan` 和 `build` 做基础分工，再用自定义 agent 补 `triager`、`reviewer`。

### 1.3 通用触发命令

建议从少数明确命令开始，不要一开始做全自动。

可用命令：

- `/oc triage`：只分析 issue，不改代码
- `/oc repro`：尝试复现问题，输出复现步骤和日志
- `/oc plan`：输出改动计划和验证方案，不改代码
- `/oc fix`：允许创建分支并提交 PR
- `/oc review`：审查当前 PR，不直接修改
- `/oc docs`：文档修复或说明补全

建议限制：

- 只有 maintainer、collaborator 或带特定 label 的 issue 可以触发写操作
- 新 contributor 的 issue 默认只走 `triage` 和 `repro`
- 所有安全、发布、权限、外部 API 变更默认需要人工批准

### 1.4 通用文件结构

推荐在每个目标仓库里加这些文件：

```text
AGENTS.md
opencode.jsonc
.github/workflows/opencode.yml
.github/workflows/opencode-review.yml
docs/maintainer-agent-playbook.md
docs/agent-risk-policy.md
docs/agent-verification-matrix.md
```

如果仓库不希望接收 agent 相关文件，可以把这些文件维护在独立的运维仓库里，通过 OpenCode instructions 或远程 rules 注入。

### 1.5 通用 GitHub Action 模板

OpenCode 官方 GitHub 集成支持在 issue、PR 评论中通过 `/opencode` 或 `/oc` 触发，并在 GitHub Actions runner 内执行。下面是通用模板，实际项目要替换模型、权限和 prompt。

```yaml
name: opencode

on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]

jobs:
  opencode:
    if: contains(github.event.comment.body, '/oc') || contains(github.event.comment.body, '/opencode')
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: write
      pull-requests: write
      issues: write
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 1
          persist-credentials: false

      - uses: anomalyco/opencode/github@latest
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        with:
          model: anthropic/claude-sonnet-4-20250514
          prompt: |
            Follow AGENTS.md and docs/maintainer-agent-playbook.md.
            If this request touches a high-risk area, stop after planning and ask for maintainer approval.
```

### 1.6 通用风险分级

`P0: 禁止自动执行`

- 发布、签名、上传 artifact
- 修改 secret、token、权限、CI 凭据
- 安全漏洞公开细节
- 删除大量代码或历史迁移

`P1: 只能 plan/review，不能直接改`

- 公共 API、ABI、CLI 行为变化
- 编译器、runtime、sandbox、权限系统
- 跨模块重构
- 性能路径改动

`P2: 可以改，但必须 PR 审查`

- 小型 bugfix
- 单测补全
- 错误信息改善
- 文档和示例同步

`P3: 可以自动化程度最高`

- 拼写、链接、注释
- issue triage
- 测试失败日志整理
- changelog 草稿

## 2. Hermes 实施手册

### 2.1 项目画像

Hermes 是 JavaScript engine，维护系统要尊重它的工程特征：

- GitHub 可接受普通 PR，但 Meta 内部仓库是 source of truth，并会同步到 GitHub
- 主要语言和验证面是 C++、JavaScript、CMake、Ninja、Python 测试工具
- Hermes 官方构建文档要求 CMake、Ninja、ICU、Python、zip 等依赖
- 官方测试入口包括 `check-hermes` 和 test262 相关脚本
- 代码风格要求使用仓库提供的 `.clang-format` 和 `utils/format.sh`
- 大型改动或外部 API 变更应先开 issue 讨论
- 安全问题不应公开发 issue，应走 Meta/Facebook 安全披露流程

### 2.2 适合 agent 自动化的任务

优先开放：

- 文档修复和构建说明更新
- 小型测试补全
- issue 复现和最小复现用例整理
- 编译失败日志分析
- `clang-format` 格式化遗漏
- 单文件、小范围 C++ bugfix
- test262 子集失败归因

谨慎开放：

- JIT、bytecode、GC、parser、optimizer 相关改动
- 影响 React Native 集成的行为变化
- 对外 CLI 参数、bytecode 格式、debugger 协议变化
- 性能优化但没有 benchmark 数据的改动

禁止自动执行：

- 发布版本
- 变更许可证、版权头、CLA 相关流程
- 公开安全漏洞细节
- 大规模重写 compiler/runtime

### 2.3 Hermes 推荐工具栈

基础：

- `OpenCode`
- `GitHub Actions`
- `cmake`
- `ninja`
- `clang-format`
- `python3`
- `git worktree`

可选：

- `Docker` 或 `devcontainer` 固定 C++ 构建依赖
- `ccache` 降低 CI 成本
- `clawhip` 推送构建和测试状态
- `oh-my-codex` 管理长期定位任务

### 2.4 Hermes 仓库规则文件

建议新增 `AGENTS.md`，核心内容如下：

```markdown
# Hermes Agent Rules

This repository is the Meta Hermes JavaScript engine.

## Workflow

- Prefer small, reviewable changes.
- For public API, bytecode format, React Native integration, parser, optimizer, runtime, GC, debugger, or security-sensitive changes, stop after planning and ask for maintainer approval.
- Large features or external-facing API changes require an issue discussion before implementation.
- Do not claim CLA completion or modify legal process files.

## Build

- Configure with `cmake -S hermes -B build -G Ninja` when working from a parent workspace.
- Build with `cmake --build ./build`.
- Run focused tests first, then `cmake --build ./build --target check-hermes` when feasible.
- For test262 work, use `utils/testsuite/run_testsuite.py` with a built Hermes binary and a local test262 checkout.

## Style

- Match surrounding C++ style.
- Run `utils/format.sh` or `clang-format` using the repository config.
- Add tests for code changes when practical.

## Output

- PRs must include the problem, the change, tests run, and remaining risk.
- If tests cannot run in the current environment, say exactly why.
```

如果 agent 配置不在 Hermes 仓库内，可以通过 `opencode.jsonc` 引用外部规则：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    "AGENTS.md",
    "CONTRIBUTING.md",
    "doc/BuildingAndRunning.md",
    "docs/maintainer-agent-playbook.md"
  ]
}
```

### 2.5 Hermes 触发策略

推荐 labels：

- `agent:triage`
- `agent:repro`
- `agent:docs`
- `agent:fix-small`
- `agent:needs-maintainer-approval`
- `agent:blocked`

触发规则：

- 新 issue 默认只做 triage，不直接改代码
- maintainer 评论 `/oc repro` 时允许拉取上下文、构建和复现
- maintainer 评论 `/oc fix` 且 issue 带 `agent:fix-small` 时允许开 PR
- PR review comment 中的 `/oc` 只允许修改当前 PR 分支上的局部问题
- 涉及 parser、optimizer、runtime、bytecode、GC、安全和 React Native 集成时，agent 必须先输出 plan

### 2.6 Hermes 验证矩阵

最小验证：

```bash
cmake -S hermes -B build -G Ninja
cmake --build ./build
cmake --build ./build --target check-hermes
```

格式化：

```bash
hermes/utils/format.sh
```

test262 子集：

```bash
hermes/utils/testsuite/run_testsuite.py -b ~/hermes_build ~/test262/test/intl402
```

高风险变更补充：

- Release build
- ASan build
- 相关 test262 子集
- 对比修改前后的失败数量
- 如果是性能改动，必须有前后数据

### 2.7 Hermes 推荐落地步骤

第 1 周：

- 添加 `AGENTS.md`
- 添加 `opencode.yml`，只开放 comment 触发
- 只允许 `/oc triage`、`/oc repro`、`/oc docs`
- 建立 label 策略

第 2 周：

- 开放 `agent:fix-small` 的 `/oc fix`
- 加入 reviewer prompt
- PR 模板要求列出构建、测试和风险
- 把构建日志和失败摘要推送到通知频道

第 3 周：

- 为 parser、runtime、bytecode、GC 加单独 rules
- 引入 worktree 或容器缓存
- 加入 test262 子集选择脚本
- 对长期复现任务接入 `oh-my-codex` 或本地 tmux

### 2.8 Hermes 成功标准

MVP 算成功的标准：

- agent 能稳定复现或解释 issue
- 文档和小型测试 PR 不需要人工反复修正流程问题
- 每个 PR 都有清楚的测试结果
- maintainer 能一眼看出风险和未验证部分

## 3. OpenCode 实施手册

### 3.1 项目画像

OpenCode 是 agent 工具自身，所以它有一个特别的风险：用 agent 改 agent 平台时，容易把权限、工具调用、模型配置、GitHub automation 这类核心行为改坏。

当前仓库特征：

- 主仓库是 `anomalyco/opencode`
- 默认开发分支是 `dev`
- 根 `package.json` 使用 `bun@1.3.14`
- 根脚本包含 `lint`、`typecheck`，但根 `test` 明确不是运行测试入口
- workspace 覆盖 `packages/*`、`packages/console/*`、`packages/sdk/js`、`packages/slack` 等
- OpenCode 官方支持 `AGENTS.md`、custom agents、references、GitHub Action 触发

### 3.2 适合 agent 自动化的任务

优先开放：

- 文档、示例、配置说明
- CLI 错误提示改善
- 小型 UI 文案或状态显示
- issue triage
- PR review 辅助
- 插件文档和 SDK 示例
- 单包内的小型 bugfix

谨慎开放：

- provider、model、auth、permission、policy、tool execution
- GitHub app / action 行为
- sandbox、file edit、shell command 相关逻辑
- session、storage、share、server API
- package manager、postinstall、native dependency

禁止自动执行：

- 默认权限放宽
- secrets 或 token 处理逻辑
- 自动执行远程代码的路径
- 发布、签名、release pipeline
- 修改 CI 凭据、GitHub app 权限

### 3.3 OpenCode 推荐工具栈

基础：

- `OpenCode`
- `GitHub Actions`
- `bun`
- `turbo`
- `oxlint`
- `TypeScript`
- `Playwright`，用于 Web/desktop 相关变更

增强：

- `clawhip` 推送 agent 任务状态
- `oh-my-codex` 管理跨包重构的计划和审查
- GitHub branch protection
- CODEOWNERS 按 package 路由

### 3.4 OpenCode 仓库规则文件

建议 `AGENTS.md` 写成“自举项目”的风格：

```markdown
# OpenCode Maintainer Agent Rules

This repository implements OpenCode itself. Treat changes to permissions, policy, provider integration, tool execution, GitHub automation, sandboxing, secrets, and release behavior as high risk.

## Default Mode

- Use planning mode for high-risk areas.
- Prefer narrow, package-local changes.
- Do not relax default permissions without maintainer approval.
- Do not modify release or signing workflows unless explicitly requested by maintainers.

## Commands

- Install dependencies with `bun install`.
- Lint with `bun run lint`.
- Typecheck with `bun run typecheck`.
- Do not use root `bun test` as the test command; inspect the affected package for its test entrypoint.

## Verification

- For CLI behavior, run the relevant package command or focused test.
- For web or desktop UI, run the relevant dev server and capture screenshots when possible.
- For GitHub Action changes, validate workflow syntax and describe required permissions.

## PR Output

- Explain the affected package.
- List commands run.
- Call out any permissions, auth, provider, or sandbox implications.
```

建议 `opencode.jsonc` 配置自定义 agents：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    "AGENTS.md",
    "docs/maintainer-agent-playbook.md"
  ],
  "agent": {
    "triage": {
      "mode": "primary",
      "prompt": "Classify issues, identify the affected package, request missing reproduction details, and avoid file edits."
    },
    "security-review": {
      "mode": "subagent",
      "prompt": "Review changes for permissions, secrets, sandboxing, provider auth, remote execution, and GitHub automation risk."
    },
    "docs-maintainer": {
      "mode": "subagent",
      "prompt": "Improve docs and examples while preserving existing terminology and config semantics."
    }
  }
}
```

### 3.5 OpenCode 触发策略

推荐 labels：

- `agent:triage`
- `agent:docs`
- `agent:review`
- `agent:fix-small`
- `agent:security-review`
- `agent:blocked`

触发规则：

- issue 打开时自动 triage，但默认不发长评论
- `/oc docs` 可直接修文档和示例
- `/oc fix` 只对 `agent:fix-small` 生效
- PR 自动 review 时只读，不直接 push commit
- 涉及 `provider`、`permission`、`policy`、`auth`、`github`、`sandbox`、`tool` 关键路径时自动切到 `security-review`

### 3.6 OpenCode 验证矩阵

基础验证：

```bash
bun install
bun run lint
bun run typecheck
```

注意：

- 根 `bun test` 当前不是有效测试入口
- agent 必须检查受影响 package 的 `package.json`
- 如果改了 Web 或 desktop，需要对应的 dev server 和 UI 验证
- 如果改了 GitHub Action，需要检查 permissions 和事件触发条件

高风险验证：

- provider/auth 改动要检查 secret 是否会出现在日志
- permissions/policy 改动要检查默认是否更宽
- tool execution 改动要检查 shell/file edit 边界
- GitHub automation 改动要检查 fork PR、comment trigger、token scope

### 3.7 OpenCode 推荐落地步骤

第 1 周：

- 为项目补一份更严格的 `AGENTS.md`
- 启用 OpenCode GitHub Action，但只开放 `/oc triage`、`/oc docs`、`/oc review`
- 给高风险目录加 CODEOWNERS

第 2 周：

- 开放 `agent:fix-small`
- 增加 `security-review` agent
- 对 PR 自动 review 使用只读权限
- 给 GitHub Action 明确 `contents: read` 或 `contents: write` 的边界

第 3 周：

- 把常见维护任务做成 commands
- 给每个 package 写最小验证入口
- 对 UI 相关变更接入截图验证
- 把 agent 运行状态推送到通知频道

### 3.8 OpenCode 成功标准

MVP 算成功的标准：

- 文档和小型 bugfix 能稳定产生可 review 的 PR
- 高风险路径不会被 agent 静默修改
- PR review 能指出权限和 sandbox 风险
- 每次修改都能定位到具体 package 和验证命令

## 4. Linux 实施手册

### 4.1 项目画像

Linux kernel 不能按普通 GitHub 项目处理。它的维护文化是：

- patch series
- mailing list
- subsystem maintainer
- `MAINTAINERS` 路由
- plain text email
- `Signed-off-by`
- `Reviewed-by`、`Tested-by`、`Fixes`、`Cc: stable`

Linux 现在还有明确的 AI 使用规则：

- AI 工具必须遵循标准 kernel development process
- AI agent 不能添加 `Signed-off-by`
- 只有人类能认证 DCO
- 使用 AI 参与贡献时应添加 `Assisted-by`
- AI 辅助发现安全问题时要格外谨慎，不能输出冗长、夸张或未经验证的报告

### 4.2 Linux 中 agent 的正确定位

Linux 场景下，agent 不应该被设计成“自动提交补丁的机器人”。

更合适的定位：

- bug report triage assistant
- reproducer assistant
- patch draft assistant
- checkpatch/kselftest runner
- maintainer routing assistant
- cover letter draft assistant
- review comment summarizer

默认禁止：

- agent 自动发送邮件
- agent 自动添加 `Signed-off-by`
- agent 代替人类判断 DCO
- agent 独立决定安全披露路径
- agent 大规模扫全树并向 maintainer 发送低质量报告

### 4.3 Linux 推荐工具栈

基础：

- `git`
- `git worktree`
- `scripts/checkpatch.pl`
- `scripts/get_maintainer.pl`
- `git format-patch`
- `git send-email`
- `b4`
- `make`
- `kselftest`

静态分析增强：

- `sparse`
- `smatch`
- `coccinelle`
- `clang-tidy`
- `clang-analyzer`

流程增强：

- `lore.kernel.org`
- `lei`
- Patchwork
- KernelCI
- syzbot/syzkaller 上下文
- `clawhip` 通知
- `oh-my-codex` 管理长线复现和 patch v2/v3

### 4.4 Linux 本地规则文件

Linux upstream 仓库未必适合直接提交 `AGENTS.md`，建议把规则放在外部维护仓库，或者在你的本地 worktree 根目录使用未提交的 `AGENTS.md`。

建议内容：

```markdown
# Linux Kernel Agent Rules

This workflow assists Linux kernel development. It must follow upstream kernel process.

## Legal and Attribution

- Never add Signed-off-by. Only the human submitter can add it.
- If AI materially contributed to the patch, remind the human to add an Assisted-by tag.
- Do not modify license identifiers unless explicitly requested and verified.

## Patch Process

- Prepare patches as email-ready plain text.
- Use one logical change per patch.
- Use imperative mood in commit messages.
- Prefer `Fixes:` when a bug is tied to a specific commit.
- Run `scripts/checkpatch.pl` before suggesting submission.
- Use `scripts/get_maintainer.pl` to draft To/Cc lists, but ask the human to verify.

## Safety

- Do not send email automatically.
- Do not publicly disclose security details.
- If a potential security issue is AI-discovered, produce a concise private triage note and ask a human to decide the disclosure route.

## Verification

- Build only the affected subsystem when possible.
- Run focused kselftest when available.
- For each patch in a series, preserve bisectability.
```

### 4.5 Linux 触发策略

Linux 更适合本地或半自动触发，而不是 GitHub comment 触发。

推荐命令：

- `agent triage <bug report>`：分析报告是否清楚，找相关子系统
- `agent repro <report>`：整理复现环境和步骤
- `agent draft-patch <path>`：生成 patch 草稿，不签名，不发送
- `agent check-patch <series>`：跑 checkpatch 并解释结果
- `agent route <patch>`：调用 get_maintainer，生成 To/Cc 草稿
- `agent cover-letter <series>`：生成 cover letter 草稿
- `agent review-reply <mail thread>`：整理 review 意见和 v2 checklist

### 4.6 Linux patch 工作流

推荐流水线：

1. 收集 bug report、dmesg、config、复现步骤、硬件或虚拟化环境
2. 用 `rg`、`git log`、`git blame`、`MAINTAINERS` 定位子系统
3. 让 agent 输出只读 plan
4. 人类确认方向
5. agent 生成最小 patch
6. 人类 review diff
7. 跑构建、kselftest、静态分析
8. 跑 `scripts/checkpatch.pl`
9. 跑 `scripts/get_maintainer.pl`
10. 生成 `git format-patch` patch series
11. agent 生成 cover letter 草稿
12. 人类添加 `Signed-off-by`
13. 人类确认是否需要 `Assisted-by`
14. 人类用 `git send-email` 或 `b4 send` 发送

注意：

- 第 12 步不能由 agent 完成
- 第 14 步默认不自动化
- 每个 patch 必须是可单独理解、可单独 bisect 的逻辑改动

### 4.7 Linux 验证矩阵

基础：

```bash
make olddefconfig
make -j$(nproc)
scripts/checkpatch.pl --strict <patch-file>
scripts/get_maintainer.pl <patch-file>
```

子系统验证示例：

```bash
make M=drivers/net/ethernet/vendor/foo
make -C tools/testing/selftests TARGETS=net run_tests
```

静态分析示例：

```bash
make C=1 CHECK=sparse
spatch --sp-file rule.cocci file.c
```

patch 生成：

```bash
git format-patch --cover-letter -v2 base..HEAD
```

### 4.8 Linux 安全报告规则

AI 参与安全分析时，默认走更保守流程：

- 先判断是否真的跨越 trust boundary
- 不要在公开 issue 或公开列表粘贴可利用复现
- 报告必须短，先写 affected files、versions、impact、reproducer status、proposed fix
- 避免 Markdown 花哨格式，邮件应是 plain text
- 如果无法复现，不应升级成安全报告
- 如果只是普通 bug，按普通子系统流程处理

### 4.9 Linux 推荐落地步骤

第 1 周：

- 建立外部 `linux-agent-rules` 仓库
- 准备本地 `AGENTS.md`
- 做 `triage`、`route`、`check-patch` 三个命令
- 只输出报告，不生成可发送邮件

第 2 周：

- 加入 patch draft
- 加入 `checkpatch`、`get_maintainer`、`format-patch`
- 建立 v1 -> review -> v2 的任务状态记录

第 3 周：

- 接入 `b4` 和 lore 查询
- 加入 kselftest 子系统映射
- 接入静态分析工具
- 接入通知和长期任务恢复

### 4.10 Linux 成功标准

MVP 算成功的标准：

- agent 能准确找到相关 maintainer 和 mailing list 草稿
- patch 草稿不会自动签名或发送
- checkpatch 和验证结果清晰
- v2/v3 能正确整理 review feedback
- 人类 maintainer 感觉被减负，而不是被更多低质量报告打扰

## 5. 三个项目的对比决策表

| 项目 | 默认入口 | 自动改代码 | 默认产物 | 最高优先级风险 | 最关键工具 |
| --- | --- | --- | --- | --- | --- |
| Hermes | GitHub issue/PR | 可以，小范围 | PR | runtime/compiler/API 行为 | CMake, Ninja, check-hermes, test262 |
| OpenCode | GitHub issue/PR | 可以，更严格 | PR | permissions/auth/tool execution | Bun, oxlint, typecheck, GitHub Action |
| Linux | 本地任务/mail thread | 只生成草稿 | patch series 草稿 | DCO/security/maintainer noise | checkpatch, get_maintainer, b4, kselftest |

## 6. 推荐实施顺序

如果你要同时覆盖这三个项目，不建议一起铺开。建议顺序：

1. 先做 `OpenCode` 或另一个小型 GitHub 仓库
2. 再做 `Hermes`
3. 最后做 `Linux`

理由：

- OpenCode 最适合验证 GitHub comment -> agent -> PR 的闭环
- Hermes 能验证 C++ 构建、测试矩阵和性能风险
- Linux 需要邮件文化、patch series、DCO 和 maintainer 路由，最好等底座成熟后再做

## 7. 最小可落地方案

如果只想快速跑起来：

### 7.1 Hermes MVP

- 加 `AGENTS.md`
- 加 OpenCode GitHub Action
- 只开放 `/oc triage`、`/oc repro`、`/oc docs`
- 对 `agent:fix-small` 开放 `/oc fix`
- PR 必须列出 `cmake --build`、`check-hermes` 或未运行原因

### 7.2 OpenCode MVP

- 加强 `AGENTS.md`
- 对 docs、examples、small bugfix 开放 agent
- 对 permissions、provider、auth、tool execution 默认只读 plan
- PR review 使用只读权限
- 根验证使用 `bun run lint` 和 `bun run typecheck`

### 7.3 Linux MVP

- 不接 GitHub 自动 PR
- 建一个本地 rules 仓库
- 做 `triage`、`route`、`checkpatch`、`cover-letter` 四个命令
- agent 只生成 patch 草稿
- 人类负责 `Signed-off-by` 和发送邮件

## 8. 维护者操作手册模板

### 8.1 Issue triage 模板

```text
/oc triage

请判断这个 issue 是否适合 agent 处理：
- 是否有复现步骤
- 是否能定位到模块
- 是否需要更多信息
- 是否可能涉及安全、权限、API、性能或发布风险
- 如果适合，请建议 label 和下一步命令
```

### 8.2 Fix 模板

```text
/oc fix

请只处理这个 issue 中最小可验证的问题。
要求：
- 先说明计划
- 修改范围尽量小
- 添加或更新测试
- 运行项目规定的最小验证命令
- PR 描述必须包含测试结果和风险
```

### 8.3 Review 模板

```text
/oc review

请审查这个 PR：
- 是否解决了 issue 中描述的问题
- 是否引入行为回归
- 是否缺测试
- 是否触碰高风险区域
- 是否需要 maintainer 人工确认
```

### 8.4 Linux patch 草稿模板

```text
agent draft-patch

请为这个 bug 生成 patch 草稿：
- 不要添加 Signed-off-by
- 如果使用 AI 形成补丁，请提醒人类确认 Assisted-by
- 每个 patch 只做一个逻辑改动
- 生成 checkpatch 和 get_maintainer 待运行命令
- 输出 cover letter 草稿
```

## 9. 最终建议

对这三个项目，最稳妥的策略是：

- `OpenCode`：先用它验证 agent 维护闭环
- `Hermes`：用它验证 C++/engine 项目的构建、测试和高风险路径控制
- `Linux`：只做维护辅助，不做自动提交者

一句话原则：

**GitHub 项目可以让 agent 开 PR；Linux 项目让 agent 准备 patch，但不要让它替人提交。**

## 10. 参考资料

- Hermes repository：<https://github.com/facebook/hermes>
- Hermes contributing：<https://github.com/facebook/hermes/blob/main/CONTRIBUTING.md>
- Hermes build and test：<https://github.com/facebook/hermes/blob/main/doc/BuildingAndRunning.md>
- OpenCode GitHub integration：<https://opencode.ai/docs/github/>
- OpenCode rules：<https://opencode.ai/docs/rules/>
- OpenCode agents：<https://opencode.ai/docs/agents/>
- OpenCode repository：<https://github.com/anomalyco/opencode>
- Linux AI Coding Assistants：<https://docs.kernel.org/process/coding-assistants.html>
- Linux submitting patches：<https://docs.kernel.org/process/submitting-patches.html>
- Linux kselftest：<https://docs.kernel.org/dev-tools/kselftest.html>
- b4 documentation：<https://b4.docs.kernel.org/>

