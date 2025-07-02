# 常见问题解答 (FAQ)

## 🔧 关于内置yt-dlp版本问题

由于目前更新修改为每月尽量一次或者同步yt-dlp版本进行更新，或者有些用户需要自定义yt-dlp版本，但是又不想自己编译打包，但是又想使用自己版本的yt-dlp。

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

有些用户自己修改了源代码进行了Java的打包，但是又不想编译Docker，可以通过挂载文件的方式进行更新。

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

