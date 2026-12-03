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

## 发布版本

1. 在开发仓库生成正式签名 APK，确认其 applicationId 为 `io.github.maimaiguanfan.watchlink`，并读取实际的 `versionCode` 与 `versionName`。
2. 在[本仓库 Releases](https://github.com/Xposed-Modules-Repo/io.github.maimaiguanfan.watchlink/releases) 创建草稿，目标分支选择 `master`。
3. Tag 使用 `<versionCode>-<versionName>`，标题使用实际 `versionName`，正文填写该版本更新日志。例如仅当 APK 的版本号为 `versionCode=100`、`versionName=1.0.0` 时，Tag 才为 `100-1.0.0`，标题为 `1.0.0`。
4. 在发布前将正式 APK 上传为 Release 附件，确认上传完成，再发布 Release。APK 不提交进 Git 历史。
5. 后续版本递增 `versionCode`，创建对应的新 Release。避免仅替换已发布 Release 的 APK：官方说明机器人无法据此感知修改并更新标签。

官方说明：资料不完整的仓库不会展示；仓库更新会触发构建，展示更新可能需要三个工作日。

当前配置不包含 APK，也未验证 README 中的运行功能、兼容性或 APK 元数据。
