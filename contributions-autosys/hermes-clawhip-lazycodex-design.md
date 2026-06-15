# Hermes + clawship(clawhip) + LazyCodex 开源贡献自动化系统设计

日期：2026-06-15

## 命名说明

用户需求中写作 `clawship`。本文按前期工具核对结果，将这一通知路由组件落到公开项目 `clawhip` 上实现；后文统一使用 `clawhip` 指代该组件。如果后续确认存在另一个名为 `clawship` 的具体实现，只需要替换 4.5、事件路由配置和参考链接，不影响 Hermes 中枢与 worker adapter 的主体架构。

## 1. 目标

本设计描述一个通过 Discord 频道驱动的开源项目维护系统。系统使用 Hermes 作为中枢 agent，使用 LazyCodex 为 Codex 提供复杂仓库工作流约束，使用 clawhip 作为独立事件通知路由器，并允许后续接入更多 coding agent。

目标不是让机器人直接替代维护者合并代码，而是构建一个可控的贡献流水线：

- 维护者在 Discord 中用自然语言发起任务。
- Hermes 理解任务、查询项目上下文、选择合适的 coding agent。
- worker 在隔离 workspace 中修改代码、运行验证、生成 summary。
- 系统只创建 draft PR 或 patch series，最终 merge/accept 仍由维护者决定。
- clawhip 独立监听 GitHub、git、tmux、agent lifecycle、CI 等事件，并把状态推回 Discord，避免污染 Hermes 的主对话上下文。

## 2. 设计原则

### 2.1 Hermes 是控制面，不是长期 worker

Hermes 负责接收命令、规划任务、调度 worker、维护 job 状态和向用户解释结果。长时间代码修改、构建、测试、重试不应在 Hermes 主会话里完成，而应交给 worker adapter 启动的 coding agent。

这样可以避免：

- Hermes 对话上下文被日志、CI 输出、tmux 噪声撑爆。
- 一个长任务阻塞后续调度。
- notification、execution、review 混在同一个 agent 状态中。

### 2.2 通知流与思考流分离

Discord 中建议使用两个 bot：

- `HermesAgent`：交互入口，只处理维护者命令和 job 控制。
- `ClawhipNotifier`：高频事件通知，只发状态，不参与对话。

clawhip 的职责是把事件送到频道，而不是让 Hermes 轮询 GitHub、CI、tmux 或 worker 日志。

### 2.3 所有开发任务都是可审计 job

每个请求都会生成一个 job：

- 有唯一 `job_id`。
- 有明确 repo、issue/PR/url、branch、workspace、worker backend。
- 有状态机。
- 有 transcript、JSONL event、测试输出和最终 summary。
- 有 PR URL 或 patch artifact。

### 2.4 默认安全边界

- worker 不能直接 push 到主分支。
- worker 不能 merge。
- public fork PR 的代码不能和长期 secrets 运行在同一进程环境。
- Codex 默认使用 `workspace-write` 级别；`danger-full-access` 只允许在一次性容器或隔离 runner 中使用。
- GitHub token、Discord token、Codex API key 分离管理。
- 维护者显式批准后才执行高风险任务。

## 3. 总体架构

```text
Discord #contrib-autosys
  |
  | @Hermes fix issue #123 in linux-riscv-docs with codex
  v
Hermes Gateway / Hermes Agent
  |
  | maintain-project skill
  v
Contribution Orchestrator
  |
  | create job, workspace, worktree, prompt, policy
  v
Worker Adapter Layer
  |-- lazycodex + codex
  |-- codex direct
  |-- future: opencode
  |-- future: aider / swe-agent / openhands
  |
  v
Isolated Workspace
  |
  | branch, patch, tests, draft PR
  v
GitHub / CI / Mailing List
  |
  v
clawhip daemon -> Discord #contrib-autosys
```

## 4. 组件职责

### 4.1 Discord 频道

Discord 是维护者控制台。建议先只启用一个频道，例如 `#contrib-autosys`。

支持的最小命令：

```text
@Hermes start <repo> <issue-or-pr-or-url> [--agent codex] [--mode draft-pr]
@Hermes status <job_id>
@Hermes plan <job_id>
@Hermes approve <job_id>
@Hermes stop <job_id>
@Hermes retry <job_id> [reason]
@Hermes review <job_id>
```

建议所有写操作都要求：

- 消息作者在 allowlist 中。
- repo 在 registry 中。
- 任务属于允许类型。
- 默认创建 draft PR，不自动 merge。

### 4.2 Hermes Gateway / Hermes Agent

Hermes 作为中枢，运行在 VPS、工作站或私有 runner 上。

职责：

- 接入 Discord gateway。
- 维护允许用户和允许频道。
- 解析自然语言命令为结构化 job request。
- 调用 `maintain-project` skill 或本地 orchestrator API。
- 根据 repo profile 选择 worker backend。
- 读取 job store，回答 `status`、`plan`、`review`。
- 在需要人工批准时停下并向 Discord 请求确认。

Hermes 不直接承担：

- 长时间 `git bisect`。
- 大规模编译。
- CI 日志轮询。
- 高频 tmux/session 输出转发。
- 自动 merge。

### 4.3 Contribution Orchestrator

Orchestrator 是 Hermes 后面的任务状态机，可以先作为 Hermes skill 内部的一组脚本实现，后续再拆成服务。

职责：

- job 创建和状态转移。
- repo registry 管理。
- workspace/worktree 创建和清理。
- worker prompt 组装。
- worker adapter 调用。
- GitHub PR 创建。
- clawhip 事件发送。

建议状态机：

```text
requested
  -> triaged
  -> planned
  -> awaiting_approval
  -> running
  -> verifying
  -> review_ready
  -> pr_created
  -> done

failure branches:
  -> blocked
  -> failed
  -> cancelled
  -> retry_requested
```

MVP 可以用 SQLite 记录状态；多 runner 或跨机器运行时再迁移到 Postgres。

### 4.4 LazyCodex + Codex Worker

LazyCodex 是 Codex 的复杂仓库 harness。它为 Codex 提供项目记忆、计划、执行、验证、skills、hooks、routing 等工作流约束。

推荐安装方式：

```bash
npx lazycodex-ai install --no-tui --codex-autonomous
```

但 `--codex-autonomous` 只应在隔离 workspace 或容器里启用，不应在维护者日常 shell 中作为默认全局权限策略。

worker 调用建议优先使用 Codex 非交互模式：

```bash
codex exec --json --sandbox workspace-write "$(cat prompt.md)" \
  > "$JOB_DIR/codex-events.jsonl"
```

如果 prompt 较长或需要拼接 issue、diff、CI 日志：

```bash
generate_prompt "$JOB_ID" | codex exec - --json \
  > "$JOB_DIR/codex-events.jsonl"
```

Codex JSONL 事件可用于：

- 提取 plan update。
- 发现 command execution。
- 发现 file changes。
- 将 `turn.failed`、`error` 映射为 clawhip `agent.failed`。
- 将 final response 存为 job summary。

### 4.5 clawhip

clawhip 是事件到频道的通知路由器。它应作为独立 daemon 运行，并使用独立 Discord bot token。

职责：

- 接收 custom events。
- 接收 GitHub webhook 或 polling event。
- 监听 git commit、branch change。
- 监听 tmux session keyword/stale。
- 接收 Codex/Claude native hook。
- 将事件路由到 Discord 或 Slack。

推荐事件族：

```text
agent.started
agent.blocked
agent.finished
agent.failed
session.started
session.blocked
session.finished
session.failed
session.pr-created
session.test-started
session.test-finished
session.test-failed
github.issue-opened
github.issue-commented
github.pr-status-changed
git.commit
git.branch-changed
tmux.keyword
tmux.stale
```

最小配置示例：

```toml
[providers.discord]
token = "clawhip-notifier-bot-token"
default_channel = "discord-channel-id"

[dispatch]
routine_batch_window_secs = 5
ci_batch_window_secs = 300

[[routes]]
event = "agent.*"
sink = "discord"
format = "compact"

[[routes]]
event = "session.failed"
sink = "discord"
format = "alert"

[[routes]]
event = "github.pr-status-changed"
sink = "discord"
format = "compact"
```

### 4.6 GitHub 集成

GitHub 项目建议使用 GitHub App，而不是个人 PAT。

最小权限：

- contents: read/write，仅用于创建分支和提交。
- pull requests: read/write，用于创建 draft PR。
- issues: read/write，用于读取 issue、写回简短链接。
- checks: read/write，用于回写 job summary 或 verification 状态。
- metadata: read。

触发来源：

- Discord 手动命令。
- GitHub issue label，例如 `agent-ok`。
- GitHub issue comment，例如 `/agent fix with codex`。
- CI failure webhook。

MVP 先只启用 Discord 手动命令，避免 GitHub comment 被滥用。

## 5. 数据模型

### 5.1 RepoProfile

```yaml
id: linux-riscv-docs
remote: git@github.com:owner/linux-riscv-docs.git
default_branch: main
allowed_agents:
  - codex-lazy
  - codex-direct
default_agent: codex-lazy
test_commands:
  - make docs
  - markdownlint .
pr_mode: draft
require_approval_before_run: true
require_human_merge: true
```

### 5.2 Job

```yaml
job_id: job-20260615-001
repo_id: linux-riscv-docs
requested_by: discord-user-id
source_channel: discord-channel-id
source_message: discord-message-id
target:
  kind: issue
  url: https://github.com/owner/repo/issues/123
worker:
  backend: codex-lazy
  sandbox: workspace-write
branch: agent/job-20260615-001
workspace: /srv/contrib-autosys/worktrees/job-20260615-001
status: running
artifacts:
  prompt: prompt.md
  events: codex-events.jsonl
  summary: summary.md
  diff: changes.patch
  test_log: test.log
  pr_url: null
```

### 5.3 Event

```yaml
event_id: evt-...
job_id: job-20260615-001
type: session.test-failed
severity: warning
message: "markdownlint failed on docs/setup.md"
created_at: 2026-06-15T10:00:00+08:00
links:
  - kind: log
    path: /srv/contrib-autosys/jobs/job-20260615-001/test.log
```

## 6. 工作流

### 6.1 手动任务

1. 维护者在 Discord 发起：

   ```text
   @Hermes start linux-riscv-docs https://github.com/owner/repo/issues/123 --agent codex
   ```

2. Hermes 校验用户、频道、repo、任务类型。
3. Hermes 创建 job，写入 SQLite/Postgres。
4. Hermes 拉取 issue 内容、相关文件、贡献指南、最近失败 CI。
5. Hermes 生成 plan，并进入 `awaiting_approval`。
6. 维护者发送：

   ```text
   @Hermes approve job-20260615-001
   ```

7. Orchestrator 创建 worktree 和 branch。
8. worker adapter 启动 LazyCodex + Codex。
9. Codex 修改代码、运行测试、生成 summary。
10. Orchestrator 检查 dirty diff、测试结果、commit message。
11. Orchestrator push branch 并创建 draft PR。
12. clawhip 把 PR、CI、失败、blocked 等事件推送到 Discord。
13. Hermes 可在用户询问时总结当前状态和下一步。

### 6.2 CI 自动修复

CI failure 不应直接触发写权限 worker。推荐两阶段：

1. `read-only triage`：读取 CI 日志，生成失败摘要和可能修复方向。
2. `approved fix`：维护者在 Discord 批准后，worker 才创建分支和 draft PR。

这样可以避免未审查代码、恶意测试脚本或 fork PR 借 CI failure 读取 secrets。

### 6.3 Linux 邮件流项目

如果目标是 Linux kernel 这类邮件列表项目，不走 GitHub PR，而走 patch series。

额外工具：

- `b4`：获取 thread、生成/应用 patch series。
- `scripts/checkpatch.pl`：检查补丁风格。
- `scripts/get_maintainer.pl`：生成收件人列表。
- `make kselftest`、`kunit.py`、`syzkaller`：根据子系统选择验证。

输出不是 draft PR，而是：

- `v1` patch series。
- cover letter。
- change log。
- test evidence。
- recipient list。

发送邮件仍应由维护者确认。

## 7. Worker Adapter 设计

### 7.1 统一接口

所有 coding agent 都通过同一个 adapter contract 接入：

```text
prepare(job) -> workspace
run(job, prompt, workspace) -> event_stream
summarize(job, event_stream) -> summary
verify(job, workspace) -> verification_result
publish(job, workspace) -> pr_or_patch
cancel(job) -> void
```

### 7.2 Codex Lazy Adapter

职责：

- 确认 LazyCodex 已安装。
- 确认 workspace 是 git repo。
- 生成 prompt。
- 以 JSONL 模式启动 `codex exec`。
- 解析事件并发送 clawhip event。
- 检查最终 diff 和测试结果。

示例 prompt 结构：

```markdown
# Mission

Fix the issue described below in the smallest maintainable patch.

# Repository Rules

- Follow AGENTS.md and CONTRIBUTING.md.
- Do not rewrite unrelated files.
- Do not merge.
- Create a concise summary of changes and verification.

# Target

<issue/pr/url and copied body>

# Required Verification

<repo profile test commands>

# Output

Return:
- files changed
- behavior changed
- tests run
- residual risks
```

### 7.3 Direct Codex Adapter

用于较小任务或 LazyCodex 不可用时的 fallback。

```bash
codex exec --json --sandbox workspace-write "$PROMPT"
```

### 7.4 Future Adapters

后续可接入：

- opencode
- aider
- SWE-agent
- OpenHands
- custom shell worker

新增 agent 时只实现 adapter contract，不改变 Hermes/Discord/clawhip 主流程。

## 8. 目录布局

建议部署目录：

```text
/srv/contrib-autosys/
  config/
    repos.yaml
    discord.yaml
    clawhip.toml
  jobs/
    job-20260615-001/
      request.json
      prompt.md
      plan.md
      codex-events.jsonl
      summary.md
      test.log
      changes.patch
  repos/
    linux-riscv-docs.git/
  worktrees/
    job-20260615-001/
  logs/
    hermes-gateway.log
    orchestrator.log
    clawhip.log
  state/
    jobs.sqlite
```

## 9. 安全模型

### 9.1 Discord

- Hermes bot 和 clawhip bot 使用不同 token。
- Hermes 只响应 allowlist 用户和 allowlist 频道。
- 高风险命令要求二次确认。
- `stop` 和 `cancel` 命令优先级最高。

### 9.2 GitHub

- 使用 GitHub App installation token。
- token 按 job 短期生成。
- branch 命名统一为 `agent/<job_id>`。
- branch protection 要求 CI 和人审。
- 默认 draft PR。
- 不允许 agent 自己移除 draft 状态。

### 9.3 Runtime

- 每个 job 一个 worktree 或容器。
- public repo 的 untrusted code 不与长期 secrets 共存。
- `OPENAI_API_KEY` 或 `CODEX_API_KEY` 只注入到 `codex exec` 进程。
- job 完成后清理临时 token、环境变量、worktree。
- 日志中脱敏 token、cookie、private key。

### 9.4 权限策略

默认：

```text
codex exec --sandbox workspace-write
```

只有在隔离容器中才允许：

```text
codex exec --sandbox danger-full-access
```

不要在维护者主机或共享 shell 中长期配置 full access。

## 10. MVP 落地计划

### Phase 0：单机验证

- 安装 Hermes、Codex CLI、LazyCodex、clawhip。
- 创建两个 Discord bot。
- 在一个测试 repo 上跑通手动命令。
- 不启用 GitHub webhook 自动触发。

完成标准：

- `@Hermes start ...` 能创建 job。
- Codex 能在 worktree 中修改文件。
- clawhip 能把 `agent.started`、`agent.finished`、`agent.failed` 发到 Discord。
- job summary 和 diff 保存在 `/srv/contrib-autosys/jobs/<job_id>/`。

### Phase 1：Draft PR

- 接入 GitHub App。
- worker 完成后 push branch。
- 创建 draft PR。
- clawhip 通知 PR URL 和 CI 状态。

完成标准：

- agent 只能创建 draft PR。
- CI 结果能回到 Discord。
- 维护者能通过 `@Hermes status <job_id>` 获取摘要。

### Phase 2：Review Loop

- 增加独立 Reviewer worker。
- Reviewer 只读 diff、测试结果、上下文。
- Reviewer 输出风险清单。
- Hermes 将 review summary 发回 Discord。

完成标准：

- 每个 PR 有 executor summary 和 reviewer summary。
- Reviewer 发现 blocker 时，job 状态进入 `blocked` 或 `retry_requested`。

### Phase 3：多项目与多 agent

- repo registry 支持不同项目 profile。
- adapter layer 接入 opencode/aider/SWE-agent。
- 不同任务类型选择不同 worker。
- 支持 Linux patch series profile。

完成标准：

- GitHub PR 型项目和邮件 patch 型项目使用同一 Discord 控制面。
- 新增 worker 不需要改 Hermes 命令协议。

## 11. 验证策略

### 11.1 单元验证

- command parser：Discord 文本到 job request。
- repo registry：只允许已登记 repo。
- state machine：非法状态转移被拒绝。
- worker adapter：失败时返回明确错误。
- event parser：Codex JSONL 到 clawhip event。

### 11.2 集成验证

- 使用测试 repo 创建 issue。
- Discord 发起 job。
- worker 修改一个小文件。
- 自动运行测试命令。
- 创建 draft PR。
- clawhip 发出 started、test-finished、pr-created。

### 11.3 安全验证

- 非 allowlist 用户无法触发 job。
- 未登记 repo 无法触发 job。
- fork PR CI failure 只能 triage，不能直接写权限修复。
- worker 无法 push 到 protected branch。
- logs 不包含 token。

## 12. 风险与缓解

| 风险 | 缓解 |
| --- | --- |
| Hermes 上下文被通知污染 | clawhip 使用独立 bot 和独立事件路由 |
| agent 修改范围过大 | prompt 约束、diff 审查、draft PR、人审门禁 |
| CI logs 泄露 secrets | 不在 untrusted code 环境暴露长期 secrets |
| worker 卡住 | clawhip tmux/session stale 事件，Hermes `stop` 命令 |
| 多 agent 冲突 | 每个 job 独立 branch/worktree，adapter contract 隔离 |
| 自动化误操作 | 禁止 merge、禁止主分支 push、GitHub App 最小权限 |
| 工具版本变化 | repo profile 记录版本，worker 启动时输出版本到 job artifact |

## 13. 开放问题

- Hermes 的 `maintain-project` skill 是先写成本地脚本集合，还是直接拆成长期运行的 FastAPI service？
- job store 先用 SQLite 还是直接 Postgres？
- Discord 命令是否需要 slash command，还是 mention 文本即可？
- GitHub App 是否每个组织单独安装，还是一个 central app 管理多个 repo？
- LazyCodex 是否作为所有 Codex worker 默认 harness，还是只在复杂任务启用？

## 14. 推荐的第一版边界

第一版只做：

- 一个 Discord 频道。
- 两个 bot：HermesAgent、ClawhipNotifier。
- 一个 GitHub repo。
- 一个 worker backend：`codex-lazy`。
- 只支持维护者手动触发。
- 只创建 draft PR。
- 所有 merge、邮件发送、release 操作由人完成。

这能快速验证核心理念：Hermes 做中枢，LazyCodex/Codex 做执行，clawhip 做通知，维护者保留最终控制权。

## 15. 参考

- Hermes Agent: <https://github.com/NousResearch/hermes-agent>
- Hermes documentation: <https://hermes-agent.nousresearch.com/>
- clawhip: <https://github.com/Yeachan-Heo/clawhip>
- LazyCodex: <https://lazycodex.ai/>
- LazyCodex GitHub: <https://github.com/code-yeongyu/lazycodex>
- OpenAI Codex non-interactive mode: <https://developers.openai.com/codex/noninteractive>
- GitHub webhooks: <https://docs.github.com/en/webhooks>
- GitHub Checks API: <https://docs.github.com/en/rest/checks/runs>
- GitHub Actions secure use: <https://docs.github.com/en/actions/reference/security/secure-use>
- GitHub protected branches: <https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches>
