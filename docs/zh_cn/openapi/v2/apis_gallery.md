---
outline: [1,2]
---

# 图库 {#gallery}

图库接口支持按文件名关键字模糊查询，以及上传图片或视频。查询通过 `scope` 区分当前账号的私人图库和实例公共图库；上传成功后返回可直接用于卡片图标、壁纸或视频卡片的 `fileUrl`。

## 查询图库文件 {#query-gallery-files}

按文件名关键字模糊查询。`scope=private` 查询当前 token 对应账号的私人图库，`scope=public` 查询实例公共图库。关键字中的 `%` 和 `_` 按普通字符处理。

```http
GET /openapi/v2/gallery?scope=private&keyword=wallpaper&type=wallpaper&page=1&pageSize=20
Authorization: Bearer <token>
```

### 查询参数 {#query-gallery-files-params}

参数名 | 示例值 | 必填 | 说明
--- | --- | --- | ---
`scope` | `private` | 是 | `private` 当前账号私人图库；`public` 实例公共图库
`keyword` | `wallpaper` | 是 | 文件名模糊关键字，长度为 `1`–`100` 个字符；`%` 和 `_` 按普通字符处理，匹配不区分 ASCII 大小写
`type` | `wallpaper` | 否 | 文件分类：`all` 全部、`wallpaper` 壁纸、`cardIcon` 图标；默认 `all`
`page` | `1` | 否 | 页码，取值范围 `1`–`1000000`；默认 `1`
`pageSize` | `20` | 否 | 每页条数，取值范围 `1`–`100`；默认 `20`

::: details curl 示例

```bash
curl -G 'https://你的域名/openapi/v2/gallery' \
  -H 'Authorization: Bearer ieyqw0x9nngzukrrmivx84hj7l2xkr1t' \
  --data-urlencode 'scope=private' \
  --data-urlencode 'keyword=wallpaper' \
  --data-urlencode 'type=wallpaper' \
  --data-urlencode 'page=1' \
  --data-urlencode 'pageSize=20'
```

:::

### 成功响应 {#query-gallery-files-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

```json
{
  "items": [
    {
      "id": 41,
      "fileName": "blue-wallpaper.png",
      "fileUrl": "/uploads/2026/12/9/a1b2c3d4.png",
      "type": "wallpaper"
    }
  ],
  "total": 1,
  "page": 1,
  "pageSize": 20
}
```

结果按创建时间倒序，时间相同时按 `id` 倒序。`fileUrl` 为相对路径，可直接用于卡片图标、壁纸或视频地址。

### 错误响应 {#query-gallery-files-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`INVALID_ARGUMENT` | `400` | `scope`、`keyword`、`type`、`page` 或 `pageSize` 不合法
`UNAUTHENTICATED` | `401` | Authorization 头缺失或格式错误，或 token 无效/已刷新
`INTERNAL_ERROR` | `500` | 服务端查询图库失败

## 上传通用说明 {#upload-common}

表单字段 | 示例值 | 必填 | 说明
--- | --- | --- | ---
`file` | - | 是 | 上传的文件
`type` | `cardIcon` | 否 | 文件分类：`unknown` 未知、`wallpaper` 壁纸、`cardIcon` 图标。不传时按 `unknown` 处理；其他值返回 `422 VALIDATION_FAILED`

支持的扩展名：`.png`、`.jpg`、`.gif`、`.jpeg`、`.webp`、`.svg`、`.ico`、`.avif`、`.heic`、`.mp4`、`.webm`、`.ogg`。

> `fileUrl` 为相对路径，可直接用于卡片的 `icon.src`、`url` 或视频地址。

## 上传图库文件 {#upload-gallery-file}
::: warning 非 PRO 授权受限说明
每 30 分钟最多可调用 10 次本 API。
:::
上传的文件进入**当前账号的私人图库**，其他账号不可见。

```http
POST /openapi/v2/gallery/uploads
Content-Type: multipart/form-data
Authorization: Bearer <token>
```

::: details curl 示例

```bash
curl -X POST 'https://你的域名/openapi/v2/gallery/uploads' \
  -H 'Authorization: Bearer ieyqw0x9nngzukrrmivx84hj7l2xkr1t' \
  -F 'type=cardIcon' \
  -F 'file=@/path/to/icon.png'
```

:::

### 成功响应 {#upload-gallery-file-response}

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /uploads/2026/12/5/a1b2c3d4.png
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

```json
{
  "fileUrl": "/uploads/2026/12/5/a1b2c3d4.png"
}
```

### 错误响应 {#upload-gallery-file-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`UNAUTHENTICATED` | `401` | Authorization 头缺失或格式错误，或 token 无效/已刷新
`UNSUPPORTED_FILE_FORMAT` | `422` | 文件扩展名不受支持
`VALIDATION_FAILED` | `422` | `file` 缺失，或 `type` 不是 `unknown`、`wallpaper`、`cardIcon`
`GALLERY_UPLOAD_RATE_LIMIT_NON_PRO` | `429` | 实例 PRO 授权未生效时，每账号每 30 分钟超过 10 次
`UPLOAD_FAILED` | `500` | 服务端保存文件失败

::: details 限流错误响应示例

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/problem+json
Retry-After: 42
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

```json
{
  "type": "/openapi/v2/problems/GALLERY_UPLOAD_RATE_LIMIT_NON_PRO",
  "reason": "GALLERY_UPLOAD_RATE_LIMIT_NON_PRO",
  "title": "Gallery upload rate limit exceeded",
  "status": 429,
  "detail": "Private gallery upload is limited to 10 files per 30 minutes when instance PRO authorization is not active.",
  "instance": "/openapi/v2/gallery/uploads",
  "retryAfter": 42
}
```

:::

## 上传公共图库文件 <Badge type="danger" text="管理角色" /> <Badge type="warning" text="PRO" /> {#upload-public-gallery-file}

上传的文件进入**公共图库**，所有账号都可以在图库中看到并使用。该接口要求实例 PRO 授权生效，且 token 对应账号必须是管理员角色。

```http
POST /openapi/v2/publicGallery/uploads
Content-Type: multipart/form-data
Authorization: Bearer <token>
```

::: details curl 示例

```bash
curl -X POST 'https://你的域名/openapi/v2/publicGallery/uploads' \
  -H 'Authorization: Bearer ieyqw0x9nngzukrrmivx84hj7l2xkr1t' \
  -F 'type=cardIcon' \
  -F 'file=@/path/to/icon.svg'
```

:::

### 成功响应 {#upload-public-gallery-file-response}

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /uploads/2026/12/5/e5f6g7h8.svg
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

```json
{
  "fileUrl": "/uploads/2026/12/5/e5f6g7h8.svg"
}
```

### 错误响应 {#upload-public-gallery-file-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`UNAUTHENTICATED` | `401` | Authorization 头缺失或格式错误，或 token 无效/已刷新
`PERMISSION_DENIED` | `403` | token 对应账号不是管理员角色
`PRO_LICENSE_REQUIRED` | `403` | 实例 PRO 授权未开通或已过期
`UNSUPPORTED_FILE_FORMAT` | `422` | 文件扩展名不受支持
`VALIDATION_FAILED` | `422` | `file` 缺失，或 `type` 不是 `unknown`、`wallpaper`、`cardIcon`
`UPLOAD_FAILED` | `500` | 服务端保存文件失败
