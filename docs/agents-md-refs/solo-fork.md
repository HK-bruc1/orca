# Orca 单人 Fork 开发与维护

**`main` 留给上游，`personal` 留给自己。** 更新镜像不改变日用版本。只有在新版本上验证过自己的修复，才推进 `personal`。无需另开仓库、常驻 `develop`、走发布分支或给自己审批 PR。

| 分支                                   | 用途                                 | 允许的更新                             |
| -------------------------------------- | ------------------------------------ | -------------------------------------- |
| `upstream/main`                        | `stablyai/orca` 的上游代码           | 只读，定期获取                         |
| `main` → `origin/main`                 | `HK-bruc1/orca` 的默认分支、纯净镜像 | 只快进到上游，不放补丁、本文或自用配置 |
| `personal` → `origin/personal`         | 已验证的日用版本，也是新任务的基线   | 只快进到已验收的候选分支               |
| `fix/*`、`feat/*`、`chore/*`、`sync/*` | 一个问题或一次同步                   | 从 `origin/personal` 创建，合入后删除  |

首次：**1 → 2 → 3 → 6**。日常修复：**4 → 6**。每周、打包前或遇到重要修复：**2 → 5 → 6**。一次只推进一个任务，修复和同步不要混做。

命令按 Bash/Zsh 编写，逐段执行，出错即停。每次切换任务前检查 `git status -sb`，有未保存工作先处理。下列建分支、提交、推送和改配置的命令由维护者执行或明确授权，不是给代理的自动执行许可。

## 1. 首次连接上游

`origin` 必须是自己的 `HK-bruc1/orca`。先执行 `git remote -v`；若已有 `upstream`，核对地址并跳过第一条命令。只跟踪上游的 `main`，不批量拉取其他分支和标签。

```bash
git remote add --no-tags -t main upstream https://github.com/stablyai/orca.git
git config --local remote.pushDefault origin
git remote -v
```

按[开发环境说明](../development.md)准备 Node 24、仓库锁定的 pnpm、Bun 和原生编译工具。每个终端先 `export ORCA_BACKGROUND_LAUNCH=1`（PowerShell：`$env:ORCA_BACKGROUND_LAUNCH='1'`）。首次安装及相应锁文件变化后执行：

```bash
pnpm install --frozen-lockfile
pnpm -C mobile install --frozen-lockfile
```

## 2. 快进镜像，不动日用版本

```bash
git fetch --no-tags origin
git fetch --no-tags upstream main
git rev-list --left-right --count main...origin/main
git rev-list --left-right --count origin/main...upstream/main
```

每行依次是左侧独有、右侧独有的提交数。**两行左列都为 0 才继续**。否则停止，先定位并保全独有提交，不强推、不重置、不用“丢弃更改”。首次允许工作区仅有第 3 步列出的规范草稿；若 Git 提示会覆盖文件，先备份草稿再处理。

直接用上游引用更新远端镜像，不推送当前工作分支。推送成功后才快进本地 `main`。

```bash
git push origin refs/remotes/upstream/main:refs/heads/main &&
  git switch main &&
  git merge --ff-only origin/main
```

Orca 的[内置 Fork 同步](../../src/shared/git/remotes/git-fork-sync.ts)也只会尝试快进远端 `origin/main`；有独有提交时会拒绝。它不会切换本地分支，也不会更新 `personal`。初期保留手动确认即可。

## 3. 首次建立日用线

分别用 `git branch --list personal` 和 `git branch -r --list origin/personal` 检查本地与远端。两者都不存在时才执行下列命令。换机器时若已有远端日用线，用 `git switch --track origin/personal` 恢复，不重复初始化。

```bash
git switch --no-track -c personal main &&
  git push -u origin personal &&
  git switch --no-track -c chore/solo-workflow
```

确认 `git branch --show-current` 是 `chore/solo-workflow`，再把这三份规范草稿纳入版本管理：

```bash
git add -- AGENTS.md docs/agents-md-refs/solo-fork.md docs/agents-md-refs/fork-patches.md
git diff --cached
git commit -m "docs(fork): define solo maintenance workflow"
```

接着执行第 6 步。此后打开仓库时以 `personal` 为工作基线，别把 GitHub 默认分支 `main` 当作日用版本。

## 4. 修复一个问题

1. 先看上游 issue、关联 PR 和上游当前行为。写清“怎样复现 → 期望结果 → 如何验收”。若上游已修，走同步，不再写第二份实现。个人偏好不必另开公开 issue。
2. 从已验证版本开短分支。分支名用 `fix/<编号或主题>`、`feat/<主题>` 或 `chore/<主题>`。例如：

   ```bash
   git fetch --no-tags origin &&
     git switch --no-track -c fix/terminal-paste origin/personal
   ```

3. 先复现再修改，优先现有设置、插件或局部修复。一个可撤销的行为对应一个 `fix(scope): …` 或 `feat(scope): …` 提交。只暂存相关文件，检查 `git diff --cached`。不要顺带重构、更新版本号、改发布流程或格式化无关代码。
4. 需要跨版本保留的修复，在[补丁清单](./fork-patches.md)登记代码提交、复测步骤和退出条件。清单另作 `docs(fork): …` 提交，便于单独回馈代码。纯文档、普通同步不登记。

普通修复不另写方案。涉及数据迁移、权限、更新源或跨进程协议时，先说明兼容性、失败处理和回退办法；不可逆变更先备份并验证恢复路径。

## 5. 把上游更新带入日用线

完成第 2 步后，先看 `git log -20 --oneline origin/personal..origin/main`。没有新提交就切回 `personal`。有更新则在临时分支合并，**保留上游父提交，不 squash、不 rebase 日用历史**：

```bash
tip=$(git rev-parse --short=12 origin/main) &&
  git switch --no-track -c "sync/$tip" origin/personal &&
  git merge --no-ff --no-commit "$tip"
```

- 有冲突：用 `git status` 逐文件核对上游改动与补丁意图，只暂存已解决的文件，不整批选择 ours/theirs。无法判断就 `git merge --abort`，切回 `personal`，日用版本不变。重试同一版本时用 `sync/<短 SHA>-2` 等新名称，避免覆盖之前的工作。
- 上游疑似已修：在不含个人补丁的镜像上复验。合并时保留官方实现，只去掉多余差异；若已无差异，只更新清单，不能直接反向撤销官方修复。
- 检查暂存差异；仅在确有合并进行且冲突全部解决后提交。若锁文件变化，按第 1 步更新依赖。

```bash
git diff --cached --stat
git diff --cached --check
git commit -m "chore(sync): merge upstream/main at $tip"
git merge-base --is-ancestor "$tip" HEAD
git diff --stat "$tip" HEAD
```

最后两条分别确认上游已纳入历史、查看相对上游还剩哪些自用差异。逐项复测生效中的补丁，记录需退役的条目，再走第 6 步。同步失败可以让 `personal` 暂时落后，不必回退 `main`。

## 6. 自审、验证、快进

遵循 [AGENTS.md](../../AGENTS.md) 和[贡献规范](../../.github/CONTRIBUTING.md)。迭代只跑改动相关的检查，例如 `pnpm test <file.test.ts> --maxWorkers=2`。优先实际运行验证；只有高代价的静默回归才增加自动化测试。

- [ ] 复现步骤已由失败变为通过，检查过相邻正常路径。同步时额外验证启动、受影响的核心操作和补丁清单。
- [ ] 已考虑 macOS/Linux/Windows、SSH/远端、移动端和非 Git 文件夹。记录实测范围、未覆盖风险和回退方式。
- [ ] UI 遵守[设计规范](../STYLEGUIDE.md)，只用固定视口、模拟数据及隐藏渲染器的 CDP 截图或 fixture 验证，不抢焦点。不得提交真实用户数据、凭据或本机配置。

在**候选分支**完成提交后执行，不要先推进 `personal` 再检查：

```bash
git fetch --no-tags origin
git status -sb
git rev-list --left-right --count personal...origin/personal
git rev-list --left-right --count origin/personal...HEAD
git diff --stat origin/personal...HEAD
git diff --check origin/personal...HEAD
```

确认当前是 `fix/*`、`feat/*`、`chore/*` 或 `sync/*`，工作区干净、第一行计数左列为 0、第二行为 `0 N` 且 `N > 0`。否则停止，在最新日用线重新整合和验证。

对最终候选运行一次 `pnpm check:changed --base=origin/personal`，核对输出基线是 `origin/personal`，避免默认比较镜像。提交钩子不能替代门禁，不用 `--no-verify`。通过后不再切分支或改动代码，直接推送刚验收的提交：

```bash
git push origin HEAD:refs/heads/personal &&
  git switch personal &&
  git merge --ff-only origin/personal
```

推送被拒就保留候选，重新获取远端并核对差异，不强推。确认 `personal` 已更新后，用 `git branch -d <已合入的短分支>` 清理。

单人默认本地自审。需要 CI 或留存讨论时才向自己的 `personal` 开 PR，替代上述直接推送；确认目标仓库和分支，等必需检查与 `PR checks passed` 汇总门禁通过。保留合并历史和清单引用的提交，不用 squash 或 rebase 合入。

## 7. 回退、回馈与发布边界

- **未合入**：合并进行中用 `git merge --abort`；候选已提交则保留分支，切回 `personal` 即可。
- **已合入**：从 `origin/personal` 开回退分支。普通补丁用 `git revert <代码提交>`；同步先确认合并提交的第一父提交是旧日用线，再用 `git revert -m 1 <合并提交>`。更新清单并走第 6 步。撤销合并不会删除祖先关系，重试需先在候选分支撤销那次回退或补做修复。代码回退不会恢复数据库。
- **回馈上游**：从新获取的 `upstream/main` 用 `git switch --no-track -c pr/<主题> upstream/main` 开干净分支，只 `cherry-pick` 通用代码提交。以 `--base=upstream/main` 验证，只推到 `origin`，再向 `stablyai/orca:main` 提 PR。按[上游模板](../../.github/pull_request_template.md)关联真实 issue、填写验证与风险，不提交个人清单或整条 `personal`。
- **自用构建**：源码同步不等于安装包自动更新。先以 `pnpm dev --worktree-profile` 隔离开发数据。正式安装前另行确认[应用标识](../../config/electron-builder.config.cjs)、数据目录、签名及[更新源](../../src/main/updater/lifecycle/updater-setup.ts)与官方版本隔离，不直接沿用上游发布任务。
