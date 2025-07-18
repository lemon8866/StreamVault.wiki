# StreamVault Wiki

> **📝 声明：本文档全部由AI创作完成**


StreamVault 是一个多平台视频下载整合方案，支持通过小程序、快捷指令、API、WEB 等多种方式提交下载任务。

## 📚 文档导航

- [安装指南](Installation)
- [使用方法(写了一点)](Usage)
- [API 文档](API-Reference)
- [常见问题](FAQ)


### 🎯 平台支持

状态说明：

- ✅ 支持
- ❌ 不支持
- 🤔 考虑中
- 🔨 开发中
- 🚀 未来会做


| 平台      | 单链接 | 收藏/作品/主页 | 下载类型     | 备注                                              |
| --------- | ------ | -------------- | ------------ | ------------------------------------------------- |
| 抖音      | ✅     | ✅             | HTTP/Aria2   |                                                   |
| 哔哩哔哩  | ✅     | ✅             | HTTP/Aria2   |                                                   |
| YouTube   | ✅     | 🔨             | 仅支持yt-dlp | 备注①  |
| Twitter   | ✅     | 🔨             | 仅支持yt-dlp | 备注① |
| Instagram | ✅     | 🤔             | 仅支持yt-dlp | 备注① |
| TikTok    | ✅      | 🤔             | 暂时通过yt-dlp|                                                   |
| 快手      | ✅     | 🤔             | HTTP/Aria2   |备注② |
| 微博      | ✅     | 🤔             | 暂时通过yt-dlp |                                                   |
| 红薯      | ✅     | 🤔             | 暂时通过yt-dlp |                                                   |
| 通用平台  | ✅     | ❌            |  仅支持yt-dlp| 备注③ |

* **通用平台**：除抖音、哔哩哔哩、快手外的所有平台，包括但不限于YouTube、Twitter、Instagram、微博、小红书等，均通过yt-dlp处理。详细支持列表请参考[yt-dlp官方支持站点文档](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md)。
* 这里通用平台只是代表没有适配生成NFO 等一些小细节问题
* 由于红薯 微博 TikTok 未添加处理 所以 暂时走通用平台进行处理
* 通用平台支持什么具体请自测
* 备注①： docker版自带 避免产生过多ts文件 还需要合并 麻烦
* 备注②： 未测试Aria2,同时如果出现captcha 自行去APP或web验证后在测试 本处不处理captcha
* 备注③： docker版自带 不接受issues 具体支持地址参考yt-dlp仓库

## 🚀 核心特性

- 多平台支持：覆盖主流视频平台
- 多种下载方式：支持 HTTP/Aria2/yt-dlp
- 多端接入：小程序、快捷指令、API、WEB
- 收藏夹监控：自动检测更新
- Docker 支持：快速部署

## ℹ️ 版本信息

当前版本：250513

## 📝 贡献

欢迎提交 Issue 和 Pull Request！ 