# Git 与 GitHub 操作手册

来源视频：[Git+Github核心概念大串讲，从零到一全攻略，详细实战教程](https://www.bilibili.com/video/BV1ySLc6QEcB/)

> 说明：B 站公开接口未返回该视频字幕，本文根据视频标题、简介、公开分章和 Git/GitHub 标准工作流整理为可执行操作手册。

## 1. 核心概念

Git 是本地版本控制工具，负责记录代码历史；GitHub 是远程代码托管平台，负责备份代码、多人协作、Pull Request、Issue、开源贡献等。

常见概念：

- 工作区：电脑里正在编辑的项目文件。
- 暂存区：准备进入下一次提交的文件集合。
- 本地仓库：项目中的 `.git` 目录，保存 commit 历史。
- 远端仓库：GitHub 上的仓库。
- commit：一次代码快照。
- branch：指向某个 commit 的分支指针。
- main/master：默认主分支。
- origin：默认远端仓库名。
- HEAD：当前所在提交位置。

## 2. 首次配置 Git

检查 Git 是否安装：

```bash
git --version
```

配置用户名和邮箱：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

查看配置：

```bash
git config --global --list
```

建议设置默认分支名为 `main`：

```bash
git config --global init.defaultBranch main
```

## 3. 本地仓库基础流程

新建项目并初始化 Git：

```bash
mkdir my-project
cd my-project
git init
```

查看仓库状态：

```bash
git status
```

把文件加入暂存区：

```bash
git add 文件名
git add .
```

提交版本：

```bash
git commit -m "init: 初始化项目"
```

查看提交历史：

```bash
git log
git log --oneline --graph --decorate --all
```

日常最常用流程：

```bash
git status
git add .
git commit -m "feat: 完成某个功能"
```

## 4. 暂存区与撤销操作

查看工作区改动：

```bash
git diff
```

查看暂存区改动：

```bash
git diff --staged
```

取消暂存：

```bash
git restore --staged 文件名
```

丢弃工作区修改：

```bash
git restore 文件名
```

撤销最近一次提交，但保留代码并保持暂存状态：

```bash
git reset --soft HEAD~1
```

撤销最近一次提交，保留文件修改但取消暂存：

```bash
git reset HEAD~1
```

危险操作：撤销提交并丢弃代码修改：

```bash
git reset --hard HEAD~1
```

已经推送到远端的提交，优先使用 `revert` 生成反向提交：

```bash
git revert 提交ID
```

## 5. 分支操作

创建并切换分支：

```bash
git switch -c feature/login
```

查看本地分支：

```bash
git branch
```

查看所有本地和远端分支：

```bash
git branch -a
```

切回主分支：

```bash
git switch main
```

合并分支：

```bash
git merge feature/login
```

删除本地分支：

```bash
git branch -d feature/login
```

强制删除本地分支：

```bash
git branch -D feature/login
```

推荐开发习惯：

```bash
git switch main
git pull
git switch -c feature/你的功能

# 修改代码

git add .
git commit -m "feat: 添加功能"
git push -u origin feature/你的功能
```

## 6. 连接 GitHub 远端仓库

先在 GitHub 创建一个空仓库，然后在本地执行：

```bash
git remote add origin git@github.com:用户名/仓库名.git
git branch -M main
git push -u origin main
```

如果使用 HTTPS 地址：

```bash
git remote add origin https://github.com/用户名/仓库名.git
```

查看远端仓库：

```bash
git remote -v
```

克隆已有仓库：

```bash
git clone git@github.com:用户名/仓库名.git
```

拉取远端更新：

```bash
git pull
```

推送本地提交：

```bash
git push
```

第一次推送新分支：

```bash
git push -u origin 分支名
```

## 7. GitHub 常用功能

GitHub 仓库页面常见入口：

- Code：查看代码、复制克隆地址。
- README.md：项目说明文档。
- Issues：提问题、提需求、报 bug。
- Pull Requests：提交代码合并请求。
- Actions：自动化测试、构建、部署。
- Releases：发布版本。
- Star：收藏项目。
- Fork：复制一份别人的仓库到自己账号下。

## 8. 多人协作流程

团队内部协作通常不直接在 `main` 分支上写代码，而是创建功能分支。

克隆仓库：

```bash
git clone 仓库地址
cd 仓库名
```

开始新任务：

```bash
git switch main
git pull
git switch -c feature/some-task
```

提交并推送：

```bash
# 修改代码

git add .
git commit -m "feat: 完成某任务"
git push -u origin feature/some-task
```

然后在 GitHub 上操作：

1. 打开仓库页面。
2. 创建 Pull Request。
3. 选择从 `feature/some-task` 合并到 `main`。
4. 等待团队成员 review。
5. 通过后 merge。
6. 删除远端功能分支。

本地同步主分支并删除功能分支：

```bash
git switch main
git pull
git branch -d feature/some-task
```

## 9. 参与开源项目流程

先在 GitHub 上 Fork 原项目到自己的账号。

克隆自己的 Fork：

```bash
git clone git@github.com:你的用户名/项目名.git
cd 项目名
```

添加原项目为 `upstream`：

```bash
git remote add upstream git@github.com:原作者/项目名.git
git remote -v
```

同步原项目更新：

```bash
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

开发贡献：

```bash
git switch -c fix/bug-name

# 修改代码

git add .
git commit -m "fix: 修复某问题"
git push -u origin fix/bug-name
```

然后在 GitHub 上向原项目提交 Pull Request。

## 10. 冲突处理

合并、拉取或 rebase 时可能出现冲突。

先查看冲突状态：

```bash
git status
```

打开冲突文件，会看到类似内容：

```text
<<<<<<< HEAD
当前分支的内容
=======
被合并分支的内容
>>>>>>> 分支名
```

手动编辑文件，只保留最终需要的内容，然后提交：

```bash
git add 冲突文件
git commit
```

如果是在 rebase 过程中：

```bash
git add 冲突文件
git rebase --continue
```

放弃 merge：

```bash
git merge --abort
```

放弃 rebase：

```bash
git rebase --abort
```

## 11. `.gitignore` 基础

`.gitignore` 用于排除不应该提交到仓库的文件。

常见示例：

```gitignore
# 依赖目录
node_modules/

# Python 缓存
__pycache__/
*.pyc

# 环境变量
.env
.env.local

# 系统文件
.DS_Store
Thumbs.db

# 构建产物
dist/
build/
```

已经被 Git 跟踪的文件，后来加入 `.gitignore` 不会自动失效，需要先从索引移除：

```bash
git rm --cached 文件名
```

## 12. SSH 连接 GitHub

生成 SSH Key：

```bash
ssh-keygen -t ed25519 -C "你的邮箱"
```

查看公钥：

```bash
cat ~/.ssh/id_ed25519.pub
```

把公钥复制到 GitHub：

1. 打开 GitHub。
2. 进入 Settings。
3. 进入 SSH and GPG keys。
4. 点击 New SSH key。
5. 粘贴公钥并保存。

测试连接：

```bash
ssh -T git@github.com
```

## 13. 推荐提交信息格式

常见提交类型：

- `feat`：新增功能。
- `fix`：修复问题。
- `docs`：文档修改。
- `style`：格式调整，不改变逻辑。
- `refactor`：重构。
- `test`：测试相关。
- `chore`：构建、工具、依赖等杂项。

示例：

```bash
git commit -m "feat: 添加登录功能"
git commit -m "fix: 修复接口报错"
git commit -m "docs: 更新 README"
git commit -m "refactor: 优化用户查询逻辑"
```

## 14. 日常开发检查清单

开始写代码前：

```bash
git switch main
git pull
git switch -c feature/新任务
```

提交前：

```bash
git status
git diff
git add .
git diff --staged
git commit -m "类型: 本次修改说明"
```

推送后：

```bash
git push -u origin 当前分支名
```

不要提交以下内容：

- 密码。
- token。
- 私钥。
- 大型无关文件。
- 编译产物。
- 本地配置文件。

## 15. 常用命令速查

```bash
# 初始化仓库
git init

# 查看状态
git status

# 暂存文件
git add .

# 提交
git commit -m "message"

# 查看历史
git log --oneline --graph --decorate --all

# 创建并切换分支
git switch -c branch-name

# 切换分支
git switch branch-name

# 合并分支
git merge branch-name

# 添加远端
git remote add origin 仓库地址

# 查看远端
git remote -v

# 拉取
git pull

# 推送
git push

# 首次推送分支
git push -u origin branch-name

# 克隆仓库
git clone 仓库地址
```

