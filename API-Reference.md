# API 文档

> **📝 声明：本文档全部由AI创作完成**


## 🔑 接口认证

系统提供两种类型的 token：

1. **全局 token**
   - 具有完整的读写权限
   - 可以推送视频链接
   - 可以获取视频列表
   - 可以访问视频资源

2. **只读 token**
   - 仅具有读取权限
   - 不允许推送视频链接
   - 可以获取视频列表
   - 可以访问视频资源

> ⚠️ token 需要在后台管理界面设置

## 📥 视频下载接口

### 提交视频下载任务

```http
POST http://ip:port/api/processingVideos
Content-Type: application/x-www-form-urlencoded
```

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| token | string | 是 | 接口认证令牌（必须使用全局token） |
| video | string | 是 | 视频链接或分享口令 |

#### 示例

```bash
curl -X POST 'http://localhost:28083/api/processingVideos' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'token=your_global_token' \
  -d 'video=your_video_url_or_share_code'
```

## 📋 视频列表接口

### 获取视频列表

```http
POST http://ip:port/api/findVideos
Content-Type: application/x-www-form-urlencoded
```

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| token | string | 是 | 接口认证令牌（支持全局token和只读token） |
| pageNo | number | 是 | 页码，从1开始 |
| pageSize | number | 是 | 每页数量 |
| videodesc | string | 否 | 视频描述筛选 |
| videoname | string | 否 | 视频名称筛选 |
| videoplatform | string | 否 | 视频平台筛选 |

#### 示例

```bash
curl -X POST 'http://localhost:28083/api/findVideos' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'token=your_readonly_token' \
  -d 'pageNo=1' \
  -d 'pageSize=20' \
  -d 'videoplatform=bilibili'
```

## ⚠️ 资源访问说明

对于视频播放链接和缩略图的访问，需要追加 `apptoken` 参数，支持全局token和只读token：

```
# 视频播放链接
http://ip:port/path/to/video?apptoken=your_token

# 视频缩略图
http://ip:port/path/to/thumbnail?apptoken=your_token
```

### 示例

```
# 原始链接
http://localhost:28083/resources/video.mp4

# 正确的访问方式（使用任意有效token）
http://localhost:28083/resources/video.mp4?apptoken=your_token
```

## 📝 注意事项

1. 所有接口均使用 POST 方法
2. Content-Type 需设置为 `application/x-www-form-urlencoded`
3. 分页参数 `pageNo` 从1开始计数
4. 资源访问必须带有 `apptoken` 参数
5. 视频推送接口仅支持全局token
6. 视频列表查询和资源访问支持全局token和只读token 