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

Xposed-Modules-Repo 组织禁用了 Actions，因此同步工作流运行在 **源码仓库 `maimaiguanfan/WatchLink`**，通过 GitHub Releases API 发布到本仓库。本仓库无需启用 Actions。

- 工作流：[Sync LSPosed module release](https://github.com/maimaiguanfan/WatchLink/actions/workflows/sync-module-release.yml)。
- 完整配置与维护说明：[MODULE_RELEASE_SYNC.md](https://github.com/maimaiguanfan/WatchLink/blob/main/.github/MODULE_RELEASE_SYNC.md)。
- 一次性配置：在[源码仓库 Actions Secrets](https://github.com/maimaiguanfan/WatchLink/settings/secrets/actions) 添加 `MODULES_REPO_TOKEN`，令牌须具有本模块仓库的 Release 写权限。外部协作者可使用仅勾选 `public_repo` 的 classic PAT；组织成员也可按组织政策配置目标仓库的 fine-grained token（Contents: Read and write）。令牌仍须符合组织的访问政策。
- 触发方式：源码仓库发布 Release 时触发，等待附件稳定后同步；另有每 15 分钟一次的补偿检查，处理延迟上传、失败和遗漏事件。
- 同步内容：更新日志、上传的附件及预发布状态。目标 Tag 根据 APK 生成 `versionCode-versionName`，标题为 `versionName`。README 与 SUMMARY 独立维护。
- 幂等与恢复：跳过已同步版本；先建草稿、上传全部附件，再公开发布。失败后继续草稿，不自动覆盖或删除已发布版本。修复包请发布新版本。
- 起始范围：默认从 `0.76.4`（`2026-12-04T02:01:24Z`）开始；已手动上传且附件一致的版本会跳过。历史版本可在源码仓库的工作流里填写 `source_tag` 手动补发。

GitHub 定时任务可能延迟，公开仓库长期无活动时也可能停用；请关注源码仓库 Actions 的状态及令牌有效期。手动运行时勾选 `dry_run` 可只验证、不发布。

## 手动发布版本（备用）

1. 在开发仓库生成正式签名 APK，确认其 applicationId 为 `io.github.maimaiguanfan.watchlink`，并读取实际的 `versionCode` 与 `versionName`。
2. 在[本仓库 Releases](https://github.com/Xposed-Modules-Repo/io.github.maimaiguanfan.watchlink/releases) 创建草稿，目标分支选择 `master`。
3. Tag 使用 `<versionCode>-<versionName>`，标题使用实际 `versionName`，正文填写该版本更新日志。例如仅当 APK 的版本号为 `versionCode=100`、`versionName=1.0.0` 时，Tag 才为 `100-1.0.0`，标题为 `1.0.0`。
4. 在发布前将正式 APK 上传为 Release 附件，确认上传完成，再发布 Release。APK 不提交进 Git 历史。
5. 后续版本递增 `versionCode`，创建对应的新 Release。避免仅替换已发布 Release 的 APK：官方说明机器人无法据此感知修改并更新标签。

官方说明：资料不完整的仓库不会展示；仓库更新会触发构建，展示更新可能需要三个工作日。

自动同步只校验 APK 的发布元数据及传输完整性，不验证 README 中的运行功能或设备兼容性。
