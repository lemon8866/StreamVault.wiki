# 安装指南

> **📝 声明：本文档全部由AI创作完成**


## 系统要求

- 支持 Docker 的设备（Linux/Windows/MacOS）
- 足够的磁盘空间用于视频存储
- 稳定的网络连接

## 第一部分：🐳 Docker 部署

### 概述

目前仅提供 Docker 方式部署，确保简单稳定的安装体验。

#### 快速启动

```bash
docker run --name stream-vault -d \
  -p 28083:28081 \
  -v /path/to/data:/app \
  -v /path/to/tmp:/tmp \
  qingfeng2336/stream-vault
```

#### 参数说明


| 参数                    | 说明                                     |
| ----------------------- | ---------------------------------------- |
| `--name stream-vault`   | 容器名称                                 |
| `-d`                    | 后台运行                                 |
| `-p 28083:28081`        | 端口映射，前面是主机端口，后面是容器端口 |
| `-v /path/to/data:/app` | 数据持久化目录                           |
| `-v /path/to/tmp:/tmp`  | 临时文件目录                             |

#### 示例

Windows 环境下运行：

```bash
docker run --name stream-vault -d -p 28083:28081 ^
  -v d:/home/spirit:/app ^
  -v d:/home/spirit/tmp:/tmp ^
  qingfeng2336/stream-vault
```

Linux/MacOS 环境下运行：

```bash
docker run --name stream-vault -d -p 28083:28081 \
  -v /home/spirit:/app \
  -v /home/spirit/tmp:/tmp \
  qingfeng2336/stream-vault
```

#### 目录结构说明

Docker 容器的 `/app` 目录包含以下重要子目录：

| 目录                      | 说明                                                                                    | 是否必需 |
| ------------------------- | --------------------------------------------------------------------------------------- | -------- |
| `/app/cookies`            | yt-dlp 的 cookie 存档位置<br>- 在web端导入后生成<br>- 注：哔哩哔哩和抖音不使用此 cookie | 可选     |
| `/app/db`                 | 数据库文件存储位置                                                                      | 必需     |
| `/app/log`<br>`/app/logs` | 日志文件目录                                                                            | 建议挂载 |
| `/app/lot`                | 与 f2 库交互的文件目录<br>⚠️ 默认为空，请勿手动操作                                    | 可选     |
| `/app/resources`          | 所有资源文件存储位置                                                                    | 必需     |
| `/app/tmp`                | 应用临时文件目录<br>- 可以随时清理<br>- 不影响核心功能                                  | 可选     |

⚠️ **重要提示：**
- 建议使用完整的 `/app` 目录挂载，而不是分别挂载子目录
- 分别挂载各个子目录仅建议 Docker 专业用户使用，可能会导致未知问题

#### 推荐的挂载方式

```bash
docker run --name stream-vault -d -p 28083:28081 \
  -v /path/to/data:/app \
  -v /path/to/tmp:/tmp \
  qingfeng2336/stream-vault
```

Windows 环境示例：
```bash
docker run --name stream-vault -d -p 28083:28081 ^
  -v d:/stream-vault:/app ^
  -v d:/stream-vault/tmp:/tmp ^
  qingfeng2336/stream-vault
```

#### 资源目录结构说明

`/app/resources` 目录下的文件组织方式根据下载模式不同而不同：

#### 1. 分享链接模式
```
/app/resources/
├── platform/           # 平台名称（如 bilibili、douyin）
    ├── odd/           # 单链下载视频存储位置
        ├── 2024/      # 按年份归档
        ├── 2023/
        └── ...
```

#### 2. 收藏夹模式
```
/app/resources/
├── platform/          # 平台名称（如 bilibili、douyin）
    ├── collection/    # 收藏夹视频存储位置
        ├── favname1/  # 收藏夹名称或任务名称
        ├── favname2/
        └── ...
```

| 目录结构 | 说明 | 示例 |
|---------|------|------|
| `/app/resources/platform/odd/yyyy` | 单链下载的视频存储位置<br>- platform: 平台英文名称<br>- yyyy: 年份 | `/app/resources/bilibili/odd/2024/` |
| `/app/resources/platform/collection/favname` | 收藏夹模式下载的视频存储位置<br>- platform: 平台英文名称<br>- favname: 收藏夹或任务名称 | `/app/resources/bilibili/collection/我的收藏/` |

## 📝 安装后配置

1. 访问 `http://your-ip:28083/admin/admin` 确认服务是否正常运行  一定要注意 是带有/admin/admin的 不然 访问首页是空白
2. 详细配置说明请参考[使用方法](Usage)

---

## 第二部分：🐄 飞牛NAS部署

### 步骤一：搜索镜像

1. 打开飞牛NAS管理界面
2. 进入「Docker」应用
3. 点击「镜像仓库」
4. 在搜索框中输入：`qingfeng2336/stream-vault`
5. 点击搜索按钮
6. 点击「下载」按钮，等待镜像下载完成


![飞牛NAS Docker镜像搜索演示](https://i.imgur.com/khYvWkh.png)

### 步骤二：配置容器

#### 1. 启动容器配置

1. 在本地镜像中找到 `qingfeng2336/stream-vault` 镜像
2. 点击「运行」按钮
3. 根据需要选择是否开启「开机自启」

![飞牛NAS Docker容器运行配置](https://i.imgur.com/tbvn2XD.png)

#### 2. 端口配置

1. 在端口配置界面中设置端口映射
2. 容器端口：`28081`
3. 主机端口：`29091`（可自定义）
4. 协议：`TCP`

![飞牛NAS Docker端口配置](https://i.imgur.com/LnlVMCm.png)

#### 3. 存储位置配置

飞牛NAS会自动识别并显示需要挂载的两个目录：

1. **应用数据目录**：`/app`
   - 选择飞牛NAS中的合适位置进行挂载

2. **临时文件目录**：`/tmp`
   - 选择飞牛NAS中的合适位置进行挂载

**注意事项：**
- 请根据您的飞牛NAS存储池配置选择合适的挂载位置
- 确保选择的目录有足够的存储空间
- 建议将数据存储在高性能存储池中
- 关于/app下目录请查阅 第一部分  Docker 部署中的说明

详细配置说明请参考[使用方法](Usage)。
