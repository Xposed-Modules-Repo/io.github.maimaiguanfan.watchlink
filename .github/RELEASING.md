# WatchLink 发布说明

本仓库用于 LSPosed 官方模块仓库的介绍与 APK 分发。模块源码在独立开发仓库维护，请勿上传到这里。

规范来源：[Xposed-Modules-Repo/submission](https://github.com/Xposed-Modules-Repo/submission)。

## 仓库信息

- 仓库：`Xposed-Modules-Repo/io.github.maimaiguanfan.watchlink`
- 模块包名：`io.github.maimaiguanfan.watchlink`
- Git 远程：`https://github.com/Xposed-Modules-Repo/io.github.maimaiguanfan.watchlink.git`
- 本地分支：`master`
- `SUMMARY`：模块首页摘要，纯文本。
- `README.md`：模块完整介绍。

在 GitHub 仓库网页的 About 设置中，将 Description 设为 `WatchLink`，将 Website 设为实际使用的支持或反馈链接。官方说明指出仓库信息的 API 修改受到限制，请在网页中设置。

## 首次推送

在本目录执行：

```bash
git add README.md SUMMARY .gitignore .gitattributes .github/RELEASING.md
git commit -m "docs: initialize WatchLink module repository"
git push -u origin master
```

## 自动同步源码仓库 Release

工作流：[Sync WatchLink releases](https://github.com/Xposed-Modules-Repo/io.github.maimaiguanfan.watchlink/actions/workflows/sync-releases.yml)。

启用前提：在仓库 **Settings → Actions → General** 中允许 GitHub Actions，并允许官方 `actions/checkout` 工作流依赖。如果 Actions 页面返回 404、推送工作流后也没有运行记录，请先检查此设置；若组织策略锁定了该选项，需要 Xposed-Modules-Repo 组织管理员启用。仅推送工作流文件不代表云端已经运行成功。

- 来源：`maimaiguanfan/WatchLink`。在源码仓库发布 Release 并上传正式 APK 后，本仓库每小时第 7、22、37、52 分钟（UTC）自动检查一次，约每 15 分钟一次。GitHub 调度可能延后，不保证即时同步。
- 首次安装从源码仓库的 `0.76.4`（发布于 `2026-12-04T02:01:24Z`）开始检查，包含此后发布的版本；已手动上传且附件校验值一致的版本会跳过。更早的历史版本不会自动补发。
- 同步更新日志、所有手动上传的 Release 附件，以及预发布状态。GitHub 自动生成的源码归档不复制；README 与 SUMMARY 独立维护。
- 从 APK 的 Manifest 读取包名、versionCode 和 versionName；包名必须为 `io.github.maimaiguanfan.watchlink`。目标 Tag 为 `<versionCode>-<versionName>`，标题为 `versionName`，不依赖源码仓库 Tag 的命名方式。
- 等待 Release 和附件至少 5 分钟未修改且 APK 已上传后才处理。下载时检查文件大小及 GitHub 提供的 SHA-256；所有 APK 必须属于相同版本。
- 先创建草稿，再上传全部附件，最后公开发布。失败会保留自动化创建的草稿供下次重试；已发布版本不会自动覆盖、删除或随上游修改附件，以符合模块仓库发布约定。修复包请在源码仓库发布新版本。
- 使用当前仓库自带的 `GITHUB_TOKEN` 和 `contents: write` 权限，无需设置个人访问令牌，也无需修改源码仓库。仓库或组织必须允许 GitHub Actions 执行工作流及写入 Releases。

需要立即检查或补发某个历史版本时，在上述 Actions 页面选择 **Run workflow**：`source_tag` 留空表示检查新版本，填写如 `0.76.3` 则只处理指定源码 Tag；勾选 `dry_run` 只验证、不发布。未完成上传或仍在 5 分钟等待期内的版本会留待后续检查。

本地验证（需要 Python 3、Git，以及 Android SDK 的 `aapt`）：

```bash
python3 -m unittest discover -s .github/scripts -p 'test_*.py' -v
python3 .github/scripts/sync_releases.py --dry-run
```

可用 `AAPT` 环境变量指定 `aapt` 完整路径，否则从 `ANDROID_HOME` / `ANDROID_SDK_ROOT` 的 build-tools 查找。

注意：GitHub 会在公开仓库连续 60 天没有活动后自动停用定时工作流；届时需在 Actions 页面重新启用。参见 [GitHub 定时工作流说明](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)。

## 手动发布版本（备用）

1. 在开发仓库生成正式签名 APK，确认其 applicationId 为 `io.github.maimaiguanfan.watchlink`，并读取实际的 `versionCode` 与 `versionName`。
2. 在[本仓库 Releases](https://github.com/Xposed-Modules-Repo/io.github.maimaiguanfan.watchlink/releases) 创建草稿，目标分支选择 `master`。
3. Tag 使用 `<versionCode>-<versionName>`，标题使用实际 `versionName`，正文填写该版本更新日志。例如仅当 APK 的版本号为 `versionCode=100`、`versionName=1.0.0` 时，Tag 才为 `100-1.0.0`，标题为 `1.0.0`。
4. 在发布前将正式 APK 上传为 Release 附件，确认上传完成，再发布 Release。APK 不提交进 Git 历史。
5. 后续版本递增 `versionCode`，创建对应的新 Release。避免仅替换已发布 Release 的 APK：官方说明机器人无法据此感知修改并更新标签。

官方说明：资料不完整的仓库不会展示；仓库更新会触发构建，展示更新可能需要三个工作日。

自动同步只校验 APK 的发布元数据及传输完整性，不验证 README 中的运行功能或设备兼容性。
