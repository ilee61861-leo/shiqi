# M5 · 工作树 Worktree：一个项目，多张书桌

## 🎯 学完你能
- 说清 worktree 和 branch 的区别与配合
- 用 worktree 同时开两个分支并行开发
- 让两个 AI 会话在不同 worktree 里同时干活、互不干扰
- 正确清理用完的 worktree

---

## 📱 理论卡片

### 卡片 5.1 · 为什么分支还不够？
分支是平行宇宙，但你只有**一张书桌**：同一时刻只能摊开一个宇宙。想切到另一个分支，得先把桌上的东西收好（commit 或 stash）。
如果你想**同时**让 AI-1 在宇宙 A 做功能、AI-2 在宇宙 B 修 bug 呢？它们会在同一张桌子上抢文件，一团糟。

### 卡片 5.2 · Worktree = 多张书桌，共用一个档案柜
```
                 ┌── 书桌1：~/ai-lab/water          （main 分支）
 档案柜 .git ────┼── 书桌2：~/ai-lab/water-feature  （feature 分支）
                 └── 书桌3：~/ai-lab/water-bugfix   （bugfix 分支）
```
- 每张书桌是一个**独立文件夹**，各自摊开一个分支。
- 所有书桌**共用同一个档案柜**（同一份 Git 历史），一张桌子上 commit，其他桌子马上能看到这个提交。
- 比复制整个项目（clone 多份）省空间，而且分支是同步的。

### 卡片 5.3 · 命令表
| 想做什么 | 命令 |
|---|---|
| 新建书桌 + 新分支 | `git worktree add ../water-feature -b feature` |
| 新建书桌，用已有分支 | `git worktree add ../water-bugfix bugfix` |
| 看有哪些书桌 | `git worktree list` |
| 撤掉一张书桌 | `git worktree remove ../water-feature` |
| 清理失效记录 | `git worktree prune` |

规则：**同一个分支同一时间只能在一张书桌上摊开**（Git 会拒绝，防止你自己跟自己打架）。

### 卡片 5.4 · Worktree × AI = 并行团队
```
终端窗口 1：cd ~/ai-lab/water-feature && claude   → "做每日目标功能"
终端窗口 2：cd ~/ai-lab/water-bugfix  && claude   → "修复刷新归零的 bug"
```
两个 AI 各自一张桌子、各自一个上下文，互不污染（这也是 M2 的"干净书桌"思想）。你像项目经理一样轮流验收，最后把两个分支合并回 main。
部分 AI CLI 已内置"在新 worktree 中启动会话"的功能（查看 `claude --help` 或文档中 worktree 相关选项）。

### 卡片 5.5 · 什么时候用，什么时候不用
✅ 适合：两个**互相独立**的任务；你想让 AI 跑一个长任务，同时自己在另一张桌上干别的；想同时对比两种实现方案
❌ 不适合：两个任务改同一批文件（合并时冲突地狱）；你还没熟练掌握分支合并（先回 M4）

### 卡片 5.6 · 注意事项
- 每个 worktree 是独立文件夹，**依赖要各自安装**（比如每个都要 `npm install`）。
- 用完记得 `remove`，不要直接手动删文件夹（会留下失效记录，需要 `prune`）。
- 新书桌的文件夹放在项目**旁边**（`../`），别放在项目里面，否则 Git 会把它当成项目文件。

---

## 💻 实验

### 实验 5.1 · 搭两张书桌（必做）
```bash
cd ~/ai-lab/water
git worktree add ../water-goal -b goal
git worktree add ../water-theme -b theme
git worktree list
```
用 VS Code 分别打开两个文件夹，观察：它们文件不同，但 `git log` 能看到彼此的提交。

### 实验 5.2 · 两个 AI 并行（必做）
开两个终端，分别在两张书桌启动 Claude Code，同时交代两个独立任务。记录：总耗时 vs 你估计的串行耗时。

### 实验 5.3 · 合并与清理（必做）
回到主书桌 `main`，依次 `git merge goal`、`git merge theme`，然后 `git worktree remove` 两张书桌，`git branch -d` 两个分支。

### 实验 5.4 · 方案 PK 赛（选做）
同一个需求（比如"加一个统计图"），两张书桌让 AI 用两种不同方式实现，你当评委，合并胜者、删除败者。

---

## 🧪 测验
1. worktree 和 clone 两份的区别？
2. 为什么同一分支不能同时在两个 worktree 里？
3. 为什么 worktree 和"干净上下文"思想很搭？
4. 删 worktree 的正确方式？
5. 什么情况下不适合并行？

## 📊 本模块通关线
- 完成一次"两个 AI 并行 → 合并 → 清理"完整流程
- `git worktree list` 最后只剩主书桌
- 并行任务总耗时 < 串行估计耗时

## 🚧 常见坑
- 在 A 书桌里以为在 B 书桌 → 终端提示符或 `pwd` 看清楚
- 忘了在新书桌装依赖 → 程序跑不起来
- 两个 AI 改了同一个文件 → 合并冲突，下次任务划分得更独立
