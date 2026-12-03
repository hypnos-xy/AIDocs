# Git 与 Git Bash：从「能用」到「面试能讲」

> 写于 2026-12-02（W01）。前半篇是概念和日常命令，后半篇是**踩过的真实场景**和**找工作要考的点**。
> 本文所有命令都在本机 Windows + Git Bash 上验证过。

---

## 0. 一句话

**Git 是管版本的程序；Git Bash 是让你在 Windows 上用 Linux 那套命令行去操作 Git 的壳。**
两者不是一回事：卸了 Git Bash，Git 还在（可以配到 PowerShell 里用）；没有 Git，Git Bash 只是个空壳。

---

## 1. Git 是什么

### 1.1 它解决什么问题

没有 Git 时，改文件靠「复制一份改个名」：

```
论文.docx
论文-最终.docx
论文-最终-真的最终.docx
论文-最终-真的最终-老板改过.docx
```

问题：不知道改了什么、谁改的、为什么改；想回到上周三的状态只能靠记忆；两个人同时改必丢东西。

Git 把每次「保存」变成一个**带作者、时间、说明、父提交**的快照，于是：

- 任何一版都能精确找回（`git log` + `git checkout <hash>`）
- 两个人各改各的分支，最后合（`merge`）
- 出问题能查是哪个提交引入的（`git bisect`、`git blame`）

### 1.2 三个区：工作区 → 暂存区 → 仓库

| 区                     | 在哪             | 你看到的是              | 对应命令                    |
| ---------------------- | ---------------- | ----------------------- | --------------------------- |
| 工作区 working tree    | 你打开的文件夹   | 文件现在的样子          | 直接改文件                  |
| 暂存区 index / staging | `.git/index`   | `git status` 里的绿色 | `git add`                 |
| 本地仓库 repository    | `.git/objects` | `git log` 里的提交    | `git commit`              |
| 远程仓库 remote        | GitHub / Gitee   | 别人的副本              | `git push` / `git pull` |

一次提交实际发生的事：

```
改文件（工作区）
  → git add（内容进 index，并写成一个 blob 对象）
  → git commit（用 index 生成 tree 对象 + commit 对象，HEAD 前移）
```

**暂存区是 Git 最反直觉、也最值钱的设计**：它让你能只提交「这次相关的改动」，而不是把调试输出也一起提交。

### 1.3 「分布式」是什么意思

每个 `git clone` 都拿到**完整历史**（不是只有最新版）。所以：

- 断网也能提交、看日志、切分支
- 远端挂了，任何一个人的本地都是一份完整备份
- 推拉只是「同步两套完整历史」，不是「向服务器上传文件」

### 1.4 分支只是一个指针（理解这句，90% 的 Git 问题都想得通）

```
        main
         ↓
A ← B ← C        ← 每个字母是一个 commit，commit 之间用父指针连着
```

`git switch -c feature` 只是**新建一个指向 C 的指针**，并把 HEAD 挪过去；不复制任何文件。
所以 Git 建分支是毫秒级的，代价只有「多一个 41 字节的文件」。

`HEAD` 表示「你现在在哪」：通常是某个分支名（`HEAD -> main`），也可以直接指某个提交（detached HEAD）。

### 1.5 提交（commit）里存了什么

- 一个指向**整棵目录树**的 `tree` 对象（不是 diff！）
- 父提交的 hash（可以有 0、1、2… 个父提交；合并提交有两个）
- 作者、提交者、时间、提交信息

看一个提交的真实内容：

```bash
git cat-file -p HEAD
git ls-tree -r HEAD --name-only | head
```

Git 存的是「快照」，但展示成「diff」，是因为比较两棵树更符合人的阅读习惯。这也是为什么 Git 切换分支很快：只是把工作区换成另一棵树。

---

## 2. Git Bash 是什么

### 2.1 它到底是什么

Git for Windows 安装包里自带的一个终端：

```
Git Bash
 ├── bash（命令行解释器，语法和 Linux 一样）
 ├── coreutils（ls / cp / rm / grep / find / sed / awk / cat / head …）
 ├── git.exe（真正的 Git 本体）
 ├── ssh.exe（连 GitHub 的 SSH）
 ├── curl、vim、tar、gzip …
 └── MSYS2 运行时（把 Linux 系统调用翻译成 Windows API）
```

它本质是 **MSYS2 环境里的一个 bash**。`ls` 看到的是 Windows 磁盘（`/e/AIPlan` 就是 `E:\AIPlan`），但路径分隔符、引号、通配符按 Linux 规则解析。

### 2.2 为什么在 Windows 上要用它

| 好处             | 说明                                            |
| ---------------- | ----------------------------------------------- |
| 命令和教程对得上 | 网上 99% 的 Git/Linux 教程都是 bash 写法        |
| 自带 Git 和 SSH  | 不用另外配                                      |
| 路径统一         | `/e/AILibrary` 比 `E:\AILibrary` 少踩转义坑 |
| 能跑 shell 脚本  | 项目的 `scripts/*.sh`、CI 脚本直接跑          |

### 2.3 它不是什么

- **不是 WSL**：WSL 是真的 Linux 内核虚拟机；Git Bash 只是 Windows 上的一个进程，不跑 Linux 程序（除非是 MSYS 编译的）。
- **不是 Git**：它只是「带 Git 的终端」。
- **不是完整的 Linux**：没有 `systemctl`、没有 `apt`、没有 root；`/` 也不是真根目录。

### 2.4 怎么确认你用的是哪个 Git

```bash
which git          # 常见结果：/mingw64/bin/git 或 /cmd/git
git --version
type -a git        # 列出所有同名命令，看 PATH 里谁在前
```

---

## 3. 两者的关系与区别

| 维度     | Git                                                  | Git Bash                                      |
| -------- | ---------------------------------------------------- | --------------------------------------------- |
| 是什么   | 版本控制系统（一个程序 + 一个 `.git` 目录）        | 终端/命令行环境（一个 shell）                 |
| 负责     | 存快照、算 hash、合并、推拉                          | 解析你敲的命令、提供 `ls/cp/grep` 等        |
| 能不能换 | 能换成 PowerShell + Git、VS Code 内置终端、IDEA 终端 | 能换成 PowerShell、cmd、WSL、Windows Terminal |
| 依赖关系 | 不依赖 Git Bash                                      | 依赖已安装的 Git（否则 `git` 命令不存在）   |
| 类比     | 像「Word 这个软件」                                  | 像「打开 Word 的那台电脑桌面」                |

一句话区分：**Git 管内容，Git Bash 管你输入。**

在 VS Code 里点「Git: 拉取」，本质是它替你执行 `git pull`；报错信息仍然是 Git 的报错，和用不用 Git Bash 无关。

---

## 4. 本机现状（2026-12-02）

```bash
git --version        # git version 2.x
which git            # /mingw64/bin/git（Git Bash 内）
ssh -T git@github.com # Hi hypnos-xy! You've successfully authenticated...
```

两个已知限制，已经处理过：

1. **HTTPS 到 github 的 443 端口不通**（`curl https://github.com` 超时、`Could not resolve host` 偶发 DNS 抖动）。
   处理：在仓库里加一条本地配置，让 https 地址自动走 SSH（22 端口）：

   ```bash
   git config url."git@github.com:".insteadOf "https://github.com/"
   ```

   `git remote -v` 里仍显示 https 地址，实际连接走 SSH。这个配置**只对当前仓库生效**（写在 `.git/config`），换仓库要重新加，或者用 `git config --global` 全局加。
2. **SSH key 在 `~/.ssh/id_ed25519`**，GitHub 已登记。换机器/重装系统要重新生成并粘贴公钥：

   ```bash
   ssh-keygen -t ed25519 -C "你的邮箱"
   cat ~/.ssh/id_ed25519.pub      # 复制整行到 GitHub → Settings → SSH keys
   ssh -T git@github.com          # 看到 Hi <用户名> 就算通
   ```

---

## 5. 常用命令（按场景背，不要按字母表背）

### 5.1 配置（一次就够）

```bash
git config --global user.name  "名字"
git config --global user.email "邮箱"
git config --global core.autocrlf true      # Windows 推荐：提交转 LF，检出转 CRLF
git config --global init.defaultBranch main
git config --global pull.rebase false       # 先明确：pull 默认 merge

git config --list --show-origin            # 看每条配置来自哪个文件（排错必用）
```

配置文件三层：系统 `<安装目录>/etc/gitconfig` → 用户 `~/.gitconfig` → 仓库 `.git/config`。**就近覆盖**。

### 5.2 拿一个仓库

```bash
git clone git@github.com:user/repo.git              # SSH（本机推荐）
git clone https://github.com/user/repo.git          # HTTPS（本机 443 不通）
git clone --depth 1 <url>                           # 只要最新一次提交，快
git init -b main                                    # 本地新建
```

### 5.3 每天都会用的「看」

```bash
git status                 # 我在哪个分支、哪些文件改了/暂存了
git status -sb             # 精简版（-s）带分支信息（-b）
git diff                   # 工作区 vs 暂存区
git diff --staged          # 暂存区 vs 上次提交（提交前必看）
git diff HEAD              # 工作区+暂存区 vs 上次提交（总变化）
git log --oneline --graph --decorate -15
git show <hash>            # 某个提交改了什么
git show <hash>:path/file  # 某个提交时点的文件内容
```

### 5.4 提交

```bash
git add <file>                 # 暂存指定文件
git add -p                     # 逐块挑着暂存（最值得学的命令）
git add -A                     # 全部（新文件+修改+删除）

git commit -m "feat: ..."      # 规范见第 7 节
git commit --amend             # 改上一次提交（还没推的时候用）

git restore --staged <file>    # 取消暂存（新写法）
git restore <file>             # 丢弃工作区改动（危险，没暂存就真没了）
```

### 5.5 分支

```bash
git branch                     # 本地分支
git branch -a                  # 含远程分支
git switch -c feature/x        # 新建并切过去
git switch main                # 切换
git switch -                   # 切回上一个分支
git merge feature/x            # 把 feature 合进当前分支
git branch -d feature/x        # 删除已合并分支
git branch -D feature/x        # 强删（有未合并提交时）
git branch -m old new          # 改名
```

### 5.6 远程

```bash
git remote -v
git remote add origin git@github.com:user/repo.git
git remote set-url origin <new-url>
git fetch origin               # 只下载，不动工作区（安全）
git pull origin main           # = fetch + merge（或 rebase）
git push -u origin main        # 第一次推，建立跟踪
git push                       # 之后直接推
git push --force-with-lease    # 改写历史后强推的安全版（比 --force 安全）
git remote prune origin        # 清掉远端已删除的分支引用
```

**`fetch` 和 `pull` 的区别是面试题**：`fetch` 只更新 `origin/main` 这个「远程跟踪分支」，你的 `main` 和文件都不动；`pull` 是 `fetch` 之后再做 `merge`/`rebase`。

### 5.7 后悔药（按危险程度从低到高）

```bash
git switch --detach <hash>     # 先「去看看」某个提交，不动任何分支
git revert <hash>              # 生成一个反向提交来抵消它（安全，可用于已推的提交）
git reset --soft HEAD~1        # 撤销提交，改动留在暂存区
git reset --mixed HEAD~1       # 默认：撤销提交，改动留在工作区（文件内容不变）
git reset --hard HEAD~1        # 危险：提交和改动一起丢
git reflog                     # 所有 HEAD 移动记录；reset 错了能从这里找回来
git stash push -m "临时保存"    # 手头没提交的改动收起来
git stash list / pop / apply / drop
```

`reflog` 是最后的保险绳：**只要提交过，就算分支删了、reset 了，90 天内都能用 reflog 找回 hash**。

### 5.8 找问题和回溯

```bash
git log -S "关键字" --oneline        # 哪次提交引入/删掉了这段字符串（pickaxe）
git log --since="2 days ago" --author="xueya"
git blame -L 10,20 file.java        # 这 11 行分别是谁哪次改的
git bisect start / bad / good       # 二分查找「哪一个提交引入了 bug」
```

### 5.9 其他值得知道的

```bash
git tag -a v0.1.0 -m "第一版"       # 附注标签（发版用）
git push origin v0.1.0
git archive --format=zip HEAD -o src.zip   # 导出源码（不带 .git）
git worktree add ../hotfix main            # 同一个仓库开第二个工作目录
git clean -nd                       # 先看会删什么（-n 预演）
git clean -fd                       # 删除未跟踪文件（危险）
```

---

## 6. 真实场景处理（都是这次遇到或容易遇到的）

### 6.1 `git pull` 报 `Could not resolve host: github.com` / 超时

```bash
nslookup github.com        # 能否解析出 IP
ping github.com            # 网络通不通
curl -sI https://github.com | head -1   # 443 通不通
ssh -T git@github.com      # 22 通不通
```

- DNS 抖动：`ipconfig /flushdns` 再试。
- 443 不通、22 通：用 SSH 或 `insteadOf`（第 4 节），不要死磕 HTTPS。
- 公司网络限制：配代理 `git config --global http.proxy http://127.0.0.1:7890`，或找管理员。

### 6.2 每次提交都提示 `CRLF will be replaced by LF`

Windows 换行是 `CRLF`，Linux 是 `LF`。做法：

```bash
git config --global core.autocrlf true
```

更稳的是在仓库里加 `.gitattributes`：

```
* text=auto
*.sh text eol=lf
*.bat text eol=crlf
```

### 6.3 `.gitignore` 写了却还在跟踪

`.gitignore` 只对**未跟踪**文件生效；已经提交过的文件不会自动消失：

```bash
git rm --cached .env            # 停止跟踪，保留本地文件
git rm -r --cached target/      # 目录同理
git commit -m "chore: 停止跟踪本地配置"
git check-ignore -v .env        # 看是哪条规则匹配的（排查神器）
```

### 6.4 不小心提交了密钥（`.env`、密码）

**删文件 + 再提交一次是不够的**——旧提交里还在，`git log -p` 一翻就有。正确顺序：

1. 立刻去平台**吊销/更换**那把 key（最重要，历史清理只是补救）。
2. 清理历史：`git filter-repo --path .env --invert-paths`（或 BFG）。
3. 强推：`git push --force-with-lease`，并通知所有协作者重新 clone。
4. 把 `.env` 加进 `.gitignore`，本次提交里加 `.env.example`。

### 6.5 提交信息写错 / 漏了文件

```bash
git commit --amend -m "正确信息"    # 只改信息
git add 漏掉的文件
git commit --amend --no-edit        # 把漏的文件并进上一次提交
```

两种情况都**只适用于还没 push 的提交**；已 push 就得 `--force-with-lease` 并确认没人基于它工作。

### 6.6 `git pull` 冲突了

```bash
git status                 # 看哪些文件 both modified
# 打开文件，删掉 <<<<<<< ======= >>>>>>> 标记，改成最终想要的样子
git add <file>
git commit                 # 完成合并提交
```

想放弃这次合并：`git merge --abort`。

### 6.7 我的分支落后 main，想「干净地」跟上

```bash
git fetch origin
git rebase origin/main     # 把我的提交搬到 main 最新之上，历史是一条直线
```

`rebase` 会**改写提交 hash**，所以：**只在「自己的、没别人用的分支」上 rebase**；公共分支用 `merge`。

冲突时：改文件 → `git add` → `git rebase --continue`；想放弃：`git rebase --abort`。

### 6.8 `detached HEAD`（游离头指针）

你 checkout 到某个提交（不是分支）时出现，此时提交的 commit 不属于任何分支，切走就可能丢：

```bash
git switch -c salvage          # 马上建个分支接住
# 或
git switch main
```

### 6.9 文件名里混进不可见字符（这次真踩了）

现象：目录里明明有 `package.json`，`pnpm dev` 却说找不到文件；`ls` 看着一切正常。
原因：文件名尾部带了 **U+200B 零宽空格**（复制粘贴/编辑器引入）。

```bash
ls -b | cat -A          # 把不可见字符显示成转义
python -c "
import os
for f in os.listdir('.'):
    if '\u200b' in f: print(repr(f))
"
```

处理：批量重命名（用 Python `os.rename`），别在资源管理器里手改——它不显示这个字符。

### 6.10 Windows 保留名导致 checkout 失败

`CON`、`PRN`、`AUX`、`NUL`、`COM1`… 这些不能当文件名。远程仓库里如果有，Windows 上 clone 会报错，只能部分检出或改名后提交。

### 6.11 仓库「坏了」/ 克隆中断

```bash
git fsck --full            # 检查对象完整性
git gc --prune=now        # 清理无用对象
```

克隆中断：删掉目录重新 clone；只想看某次提交的文件，用 `git clone --depth 1` 或直接下载 zip。

### 6.12 想回滚已经 push 的提交

```bash
git revert <hash>          # 推荐：新增一个反向提交，历史不改写
git push
```

不要对公共分支 `reset --hard` 再强推——别人的历史会对不上。

---

## 7. 提交信息怎么写（团队会看）

```
<type>(<scope>): <subject>       # ≤50 字，祈使句
                                  # 空行
<body>                            # 为什么改，不是改了什么
```

常用 type：`feat` 新功能、`fix` 修 bug、`docs` 文档、`refactor` 重构、`test` 测试、`chore` 杂项、`perf` 性能。

例：

```
fix(backend): 修正 /api/health 在容器里返回 502 的问题

原因是容器内把 127.0.0.1 当成宿主机；改用服务名 library-api。
```

好的提交信息 = 半年后你自己能看懂「为什么」。

---

## 8. 找工作要掌握到什么程度

### 8.1 必须能默写/讲清的 10 条

1. 工作区、暂存区、本地仓库、远程仓库的关系（画得出来）
2. `add` / `commit` / `push` / `pull` / `fetch` 各做了什么
3. `merge` 和 `rebase` 的区别，各自什么时候用
4. `reset --soft/--mixed/--hard` 三个模式分别动哪一层
5. `revert` 和 `reset` 的区别（为什么公共分支只能用 revert）
6. 冲突是怎么产生的、怎么解、怎么放弃
7. 分支只是指针；`HEAD` 是什么；detached HEAD 怎么救
8. `reflog` 能干什么（面试常问「误 reset 了怎么办」）
9. `.gitignore` 的生效范围；已跟踪文件怎么移出
10. commit 里存的是什么（快照 + 父指针 + 元数据），不是 diff

### 8.2 高频面试题（每题准备 2–3 句）

| 问题                               | 答题要点                                                                                                    |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `git pull` 和 `git fetch` 区别 | fetch 只更新远程跟踪分支，不动工作区；pull = fetch + merge/rebase                                           |
| `merge` vs `rebase`            | merge 保留分叉历史、生成合并提交；rebase 把提交重放到目标分支顶端、历史成直线但改写 hash；公共分支别 rebase |
| `reset` 三种模式                 | soft 只动 HEAD；mixed 再动暂存区；hard 连工作区一起动                                                       |
| 怎么撤销已推送的提交               | `git revert <hash>` 生成反向提交；不要 `reset --hard` 后强推公共分支                                    |
| 怎么找回误删的分支/提交            | `git reflog` 找 hash，`git branch <name> <hash>` 或 `git cherry-pick`                                 |
| 冲突怎么解决                       | status 看文件 → 手工合并标记 → add → commit/continue；`--abort` 可退                                   |
| 什么是 detached HEAD               | HEAD 直接指提交而非分支；要改就先 `switch -c` 接住                                                        |
| `.git` 目录里有什么              | objects（blob/tree/commit/tag）、refs、HEAD、index、config、hooks                                           |
| 大文件怎么办                       | Git LFS；或不要入库，用制品库                                                                               |
| 多人协作流程                       | 主干 + 短分支 + PR + review + CI；commit 小而完整                                                           |
| 怎么查某行是谁改的                 | `git blame -L a,b file`；配合 `git log -p` 看上下文                                                     |
| 怎么定位引入 bug 的提交            | `git bisect`（二分），或 `git log -S` 找字符串变更                                                      |
| 什么是 shallow clone               | `--depth 1` 只取最近历史，CI 里常用，省时间省空间                                                         |
| 子模块 vs 单仓                     | submodule 记录另一个仓库的某个提交，适合独立版本；单仓（monorepo）适合强耦合                                |
| Git hook 用途                      | 提交前跑 lint/测试（pre-commit）、推送前校验（pre-push），可用 husky 管理                                   |

### 8.3 团队真正会看的（比背题重要）

- **提交粒度**：一个提交只做一件事，能单独 revert。
- **分支命名的可读性**：`feat/health-version`、`fix/login-retry`，不用 `test1`、`aaa`。
- **PR 大小**：超过 400 行的 PR 基本没人认真 review。
- **不提交生成物**：`target/`、`node_modules/`、`.env`、IDE 配置。
- **出问题先看 `git status` 和 `git log`**，别急着 `--force`。

### 8.4 简历/面试里怎么表述（示例）

> 熟练使用 Git 进行日常开发：分支管理（feature 分支 + PR）、冲突解决、`rebase` 整理提交历史；能用 `reflog`/`bisect`/`blame` 定位与回滚问题；熟悉 Git hooks 与 CI 集成。

### 8.5 一周能练到位的动作

```bash
# 1. 在玩具仓库里把这套走一遍（不要在生产仓库练）
git init -b main && echo a > a.txt && git add . && git commit -m "first"
git switch -c feat/x && echo b >> a.txt && git commit -am "feat: b"
git switch main && echo c > c.txt && git add . && git commit -m "chore: c"
git merge feat/x            # 故意制造一次冲突
git reset --hard HEAD~1 && git reflog   # 再用 reflog 救回来
git stash push -m t && git stash pop
git bisect start && git bisect bad && git bisect good HEAD~2
```

---

## 9. 自测清单（能不看文档做完才算会）

- [ ] 说清 `add` 之后、`commit` 之前，文件在哪一层
- [ ] 只提交一个文件里的一部分改动（`git add -p`）
- [ ] 把最后一次提交的信息改掉，且不改变文件内容
- [ ] 撤销一次「已经 push 的」提交，并解释为什么不用 reset
- [ ] 用 `reflog` 找回一次 `reset --hard` 丢掉的内容
- [ ] 让 `.gitignore` 对已跟踪的 `.env` 生效
- [ ] 解释 `fetch` 之后 `origin/main` 变了、自己的 `main` 没变
- [ ] 在本机 443 不通的情况下，仍能 `git push` 成功（SSH 或 insteadOf）

---

## 附：本文件相关路径

- 项目仓库：`E:\AILibrary`（GitHub: hypnos-xy/AILibrary）
- 计划仓库：`E:\AIPlan`（GitHub: hypnos-xy/AIPlan）
- 沉淀库：`E:\docs`（GitHub: hypnos-xy/AIDocs）
- 本机 SSH key：`C:\Users\xueya\.ssh\id_ed25519`
