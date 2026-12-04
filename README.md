# TV 账号云同步补丁

本仓库保存 [wobuhui666/TV](https://github.com/wobuhui666/TV) 的账号云同步改动。基线为 `ui/apple-tv-redesign` 分支提交 `e780dc9507b38fd58929d4cbe40cf28d5ad2252b`。

功能包括 APK 登录（服务器地址由用户输入，无注册）、登录后立即同步（忙碌时排队等待）、本机变更后即时同步和前台约 20 秒云端检查、接口拉取、观看记录点击后直接打开播放器并按原集数和时间点续播、收藏、可移植接口、弹幕/播放设置，以及按需同步夸克/百度/UC 网盘 Cookie。服务端使用现有 tvserver 的 `/api/login`、`/api/sync/doc`、`/api/interfaces`。HTTP 会明文传输密码与 Cookie，APK 内会显示提示，Cookie 同步默认关闭。

补丁文件位于 `patches/`。在上述基线检出上依次执行：

```bash
git am patches/0001-Add-tvserver-account-sync-and-interface-picker.patch patches/0002-Record-cloud-sync-release-verification.patch patches/0003-Apply-synced-sources-and-history-immediately.patch patches/0004-Resume-saved-episode-and-position-from-history.patch patches/0005-Queue-login-sync-behind-active-automatic-sync.patch patches/0006-Sync-local-changes-promptly-and-poll-cloud-updates.patch patches/0007-Open-player-directly-from-watch-history.patch
```

构建环境及验证记录见上游的 `LOCAL_BUILD_ENV.md` 和补丁中的 `docs/testing/reports/2026-12-01-cloud-account-sync/README.md`。

本仓库不存放服务地址、账号、签名密钥或 APK。32 位 APK 由独立构建产物交付。
