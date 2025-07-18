# 常见问题解答 (FAQ)

> **📝 声明：本文档全部由AI创作完成**


## 🔧 关于内置yt-dlp版本问题

由于目前更新修改为每月尽量一次或者同步yt-dlp版本进行更新，或者有些开发者需要自定义yt-dlp版本，但是又不想自己编译打包，但是又想使用自己版本的yt-dlp。

可以通过挂载的方式进行替换升级：

```bash
# Docker 挂载方式
-v /your/local/path/yt-dlp:/usr/local/bin/yt-dlp
```

或者在 docker-compose.yml 中配置：

```yaml
volumes:
  - /your/local/path/yt-dlp:/usr/local/bin/yt-dlp
```

**注意事项：**
- 确保下载的yt-dlp二进制文件具有执行权限
- 重启容器后生效


## 🔧 关于后台服务端手动更新问题

有些开发者自己修改了源代码进行了Java的打包，但是又不想编译Docker，可以通过挂载文件的方式进行更新。

### ⚠️ 重要提示

- **latest** 标签的Java环境是 **Java 8**，请注意打包环境
- 如果打包环境为 **Java 17**，请选择 **jre17** 标签

### 📁 挂载配置

```bash
# Docker 命令行方式
-v /your/local/path/app.jar:app.jar
```

或者在 docker-compose.yml 中配置：

```yaml
volumes:
  - /your/local/path/app.jar:app.jar
```

**注意事项：**
- 确保JAR文件路径正确
- 重启容器后生效


## 🔧 通过 GitHub Actions 自己编译

### 📋 操作步骤

1. **Fork 仓库并修改工作流文件**
   
   修改以下任意一个工作流文件：
   - `.github/workflows/docker-image-multi.yml`
   - `.github/workflows/docker-image.yml`
   - `.github/workflows/docker-image-x86-jre17.yml`
   
   其中 `docker-image-multi.yml` 和 `docker-image-x86-jre17.yml` 的 Java 编译过程已经集成到 Actions 中。

2. **配置编译源**
   
   `docker-image.yml` 的编译使用本仓库的预编译 JAR 文件：
   ```
   backstage/src/main/docker/buildx/spirit-0.0.1-SNAPSHOT.jar
   ```

3. **修改 Docker Hub 配置**
   
   找到 `qingfeng2336/stream-vault` 位置，修改为自己的 Docker Hub 名称。

4. **添加仓库密钥**
   
   在 GitHub 仓库设置中添加以下密钥：
   - `DOCKER_USERNAME`
   - `DOCKERHUB_TOKEN`

5. **执行编译**
   
   完成上述配置后，即可触发 Actions 进行编译。

### 重要提示

- **yt-dlp 版本说明**：Dockerfile 中 yt-dlp 的下载地址为我 fork 的原仓库编译版本，该仓库无任何修改，只是优先编译 yt-dlp 版本，可能版本会比较激进。

- **自定义 yt-dlp 版本**：如不想使用默认版本，可自行修改对应 Dockerfile 中的 `RUN wget` 的 yt-dlp 路径及 `BUILD_VERSION` 的版本号。

