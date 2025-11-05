# 通过 GitHub Personal Access Token (Classic) 推送代码指南

## 概览
- GitHub 已禁用账户密码用于 Git 操作，需使用 Personal Access Token（PAT）。
- Classic Token 适用于大多数场景；用户名建议使用 `x-access-token`（官方推荐），或你的 GitHub 用户名。
- 本指南面向 Windows 环境，示例命令为 PowerShell。

## 一次性快速推送（不保存凭据）
- 当你只需临时推送一次，可将 PAT 嵌入 URL：
  - `git push https://x-access-token:<你的PAT>@github.com/<Owner>/<Repo>.git HEAD:main`
  - 如远端默认分支不是 `main`，替换为目标分支名，例如 `master`：
    - `git push https://x-access-token:<你的PAT>@github.com/<Owner>/<Repo>.git master:master`
- 说明：
  - `HEAD:main` 表示用当前检出分支的提交去更新远端 `main`。
  - 此方法会在命令历史中留下令牌，不建议长期或频繁使用。

## 推荐方式：使用 Windows 凭据管理器持久化认证
1) 确认使用现代凭据管理器
- `git config --global credential.helper manager-core`

2) 将 PAT 写入系统凭据（不暴露在历史中）
- 添加凭据（推荐用户名用 `x-access-token`）：
  - `cmdkey /generic:git:https://github.com /user:x-access-token /pass:<你的PAT>`
- 如果你坚持使用 GitHub 用户名也可：
  - `cmdkey /generic:git:https://github.com /user:<你的GitHub用户名> /pass:<你的PAT>`

3) 配置远程 URL（HTTPS，不嵌用户名）
- 查看：`git remote -v`
- 设置（示例）：
  - `git remote set-url origin https://github.com/<Owner>/<Repo>.git`

4) 正常推送
- 首次推送并建立上游：
  - `git push -u origin main`（若默认分支为 main）
  - 或 `git push -u origin master`（若你使用 master 分支）
- 后续直接：`git push`

## 处理非快进拒绝（non-fast-forward）
- 现象：推送到默认分支 `main` 被拒绝，提示“behind its remote counterpart”。
- 原因：远端分支已有新提交，你的本地分支落后。
- 解决：
  - 方案 A（保持线性历史，推荐）：
    - `git pull --rebase origin main`
    - 处理冲突后：`git push`
  - 方案 B（创建新分支，然后在 GitHub 发起 PR）：
    - `git push -u origin master`（将本地 master 推到远端 master）
    - 在 GitHub 打开 PR，将 `master` 合入 `main`。

## 清理与切换凭据
- 查看当前保存的凭据：`cmdkey /list`
- 删除 GitHub 凭据：`cmdkey /delete:git:https://github.com`
- 重新添加新 PAT：`cmdkey /generic:git:https://github.com /user:x-access-token /pass:<新的PAT>`

## 常见错误与排查
- `403 Permission denied`：
  - PAT 无权限（为 Classic Token 确保勾选 `repo` 范围）。
  - 使用了错误的用户名（优先用 `x-access-token`）。
  - 你对目标仓库无写权限（需被加为协作者或在有写权限的组织/团队）。
- `401 Unauthorized`：
  - PAT 过期、被撤销或填写错误。
  - 凭据管理器缓存旧凭据，先删除再重试。
- `URL using bad/illegal format`：
  - 当在 URL 中嵌入邮箱作为用户名时需 URL 编码：`name%40domain.com`。

## 安全建议
- 不要将 PAT 写入仓库文件（例如 `.env`、脚本或文档）。
- 不要把 PAT 写入 `.gitconfig` 或提交历史。
- 建议将 PAT 权限最小化：
  - Classic Token 至少勾选 `repo`，按需添加 `workflow`（如果推送触发 Actions 需写权限）。
- 如长期使用，优先选择持久化到凭据管理器方式。

## 标准工作流示例（满足“及时提交 Git”）
- 初始化/更新远程：
  - `git remote set-url origin https://github.com/<Owner>/<Repo>.git`
- 开发与提交：
  - `git add -A`
  - `git commit -m "描述本次变更"`
  - `git push`（首次可用 `git push -u origin <分支>`）

## 可选：切换到 SSH（无需 PAT）
- 生成密钥：`ssh-keygen -t ed25519 -C "你的邮箱"`
- 将 `~/.ssh/id_ed25519.pub` 添加到 GitHub → Settings → SSH and GPG keys。
- 切换远程：`git remote set-url origin git@github.com:<Owner>/<Repo>.git`
- 推送：`git push`

---
本指南适用于 Windows + HTTPS 的常见环境。如果你需要针对组织策略（如 SSO、企业账号）或 CI 场景的专门配置，可在此基础上按需扩展。