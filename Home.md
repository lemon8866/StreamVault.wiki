# StreamVault Wiki

StreamVault 是一个多平台视频下载整合方案，支持通过小程序、快捷指令、API、WEB 等多种方式提交下载任务。

## 📱 支持平台

| 平台 | 单链下载 | 收藏夹 | 下载方式 | 备注 |
|------|---------|--------|----------|------|
| 抖音 | ✅ | ✅ | HTTP/Aria2 | |
| 哔哩哔哩 | ✅ | ✅ | HTTP/Aria2 | |
| YouTube | ✅ | 🔨 | yt-dlp | docker版自带，避免产生过多ts文件 |
| Twitter | ✅ | 🔨 | yt-dlp | 未来支持其他下载方式 |
| Instagram | ✅ | 🤔 | yt-dlp | 未来支持其他下载方式 |
| TikTok | 🔨 | 🤔 | | 开发中 |
| 快手 | ✅ | 🤔 | HTTP/Aria2 | 需手动处理验证码 |
| 微博 | 🤔 | 🤔 | | 计划支持 |
| 红薯 | 🤔 | 🤔 | | 计划支持 |
| 通用平台 | ✅ | ❌ | yt-dlp | 参考yt-dlp官方支持列表 |

> 图例说明：✅ 支持 | 🔨 开发中 | 🤔 计划中 | ❌ 不支持

## 🚀 核心特性

- 多平台支持：覆盖主流视频平台
- 多种下载方式：支持 HTTP/Aria2/yt-dlp
- 多端接入：小程序、快捷指令、API、WEB
- 收藏夹监控：自动检测更新
- Docker 支持：快速部署
- 模块化设计：基于 Python f2库

## 📚 文档导航

- [安装指南](Installation)
- [使用方法](Usage)
- [API 文档](API-Reference)
- [常见问题](FAQ)

## ℹ️ 版本信息

当前版本：250513

## 📝 贡献

欢迎提交 Issue 和 Pull Request！ 