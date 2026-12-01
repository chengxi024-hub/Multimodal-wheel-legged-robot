# GitHub 上传指南

本目录已经整理成**可直接上传的 GitHub 仓库形态**：

- 已执行 `git init`，并已完成一次完整提交（分支 `main`）
- 已配置 `.gitattributes`，161 个二进制文件由 **Git LFS** 管理
- 已配置 `.gitignore`，排除 SolidWorks 临时文件 `~$*` 等

## 先看清一个限制

GitHub **网页拖拽上传**的单文件上限是 100 MB。以下 5 个文件超过 100 MB，网页上传会被拒绝，必须通过 Git LFS 推送：

| 大小       | 文件                                |
| -------- | --------------------------------- |
| 543.0 MB | `media/01_答辩视频/省赛_舒行智械_第一版.mp4`   |
| 152.1 MB | `media/01_答辩视频/省赛_舒行智械.mp4`       |
| 133.6 MB | `cad/01_整机与装配/step/000_整机.STEP`   |
| 127.7 MB | `presentations/01_省赛答辩_舒行智械.pptx` |
| 114.4 MB | `media/01_答辩视频/国赛现场_8月14日.mp4`    |

另外有 4 个文件在 50–100 MB 之间（国赛 PPT 两个版本、X_T 模型、压缩版视频），网页可以上传但会触发大文件警告。

## 方式一：Git 命令行推送（推荐）

1. 在 GitHub 网页新建一个**空仓库**，名称建议 `multimodal-wheel-legged-robot`，**不要**勾选 README、.gitignore、License。
2. 确认本机已安装 Git LFS（未安装才执行）：


   ```bash
   git lfs install
   ```
3. 本仓库已预先配置好 `origin` 远程地址，在本目录执行：
   ```bash
   cd "C:/Users/29791/WorkBuddy/2026-12-01-17-02-06/multimodal-wheel-legged-robot"
   git push -u origin main
   ```
   如需确认远程地址：`git remote -v`，应指向 `https://github.com/chengxi024-hub/multimodal-wheel-legged-robot.git`。
4. 推送完成后刷新 GitHub 仓库页面，检查 `README.md` 是否正常显示。

## 方式二：GitHub Desktop

1. 先在终端执行一次 `git lfs install`（让桌面端识别 LFS）。
2. GitHub Desktop → `File` → `Add local repository` → 选择本目录。
3. 点击 `Publish repository`，仓库名填 `multimodal-wheel-legged-robot`，设为 Public，然后发布。
4. GitHub Desktop 会自动处理 LFS 大文件；如果本机没装 Git LFS，超过 100 MB 的文件会被拒绝。

## 方式三：只用网页上传（资料会不完整）

1. 新建空仓库。
2. 在网页上传除上表 5 个大文件以外的所有文件和文件夹。
3. 这 5 个大文件之后再用方式一或方式二补传。

> 直接下载仓库 ZIP 不会包含 LFS 大文件的真实内容，只会得到指针文件。请始终用 `git clone` 或 Git LFS 获取完整资料。

## 常见报错

### 1. `Remote "origin" does not support the Git LFS locking API`

只是警告，不阻止推送。可在仓库目录执行一次来关闭：

```bash
git config lfs.https://github.com/chengxi024-hub/multimodal-wheel-legged-robot.git/info/lfs.locksverify false
```

（本仓库已配置好，无需重复执行。）

### 2. `dial tcp ... connectex: 连接超时`

这是网络到 GitHub LFS 服务超时，通常是临时波动或代理问题。先重试：

```bash
git push -u origin main
```

若反复失败，确认本机代理软件正在运行，并让 Git 显式使用代理：

```bash
git config http.proxy http://127.0.0.1:61733
git config https.proxy http://127.0.0.1:61733
```

端口 `61733` 以你本机实际代理端口为准。

### 3. 推送过程中断

重新执行同一条 `git push -u origin main` 即可，Git LFS 会续传已上传的对象，不会全部重来。

## 推送后校验

```bash
git lfs ls-files | wc -l    # 应输出 161
git ls-files | wc -l        # 应输出 173（含 README / .gitattributes / .gitignore 等）
```
