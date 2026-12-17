---
outline: [2,3]
---

# Open API `V2` 规范 <Badge type="tip" text="new" /> {#overview}

> [!tip] 必读说明
> 从 `v2.0.3` 开始支持。
> 
> OpenAPI V2 是独立的新一代 API。
> 主要覆盖独立账号下可用的项目能力，明确标注需要 `管理` 角色的接口除外。卡片、分组和私人图库接口以当前 token 对应的账号为数据边界；公共图库文件对所有账号可见，但公共图库上传与备份为实例级接口，另需 PRO 和管理角色。
>
> **部分接口在非 Pro 授权状态下调用受时间次数限制，具体可以在各接口文档中找到对应的具体受限说明**。

> [!IMPORTANT]
> V2 仅使用 `GET` 和 `POST`：读取用 `GET`，创建、更新、批量操作和上传用 `POST`。

## 基础信息 {#basics}

项目 | 说明
--- | ---
基础路径 | `http://你的域名/openapi/v2`
请求格式 | `GET` 参数放 query string；`POST` 默认 `application/json`，文件上传为 `multipart/form-data`（字段 `file`）

## 认证 {#authentication}

Token 在 `Sun-Panel` 的 `设置` → `OpenAPI` 中查看和刷新。V2 只接受 Bearer 请求头，不再接受 V1 的 `token` 请求头。

```http
Authorization: Bearer <token>
```

```http
GET /openapi/v2/itemCards?onlyName=test_baidu HTTP/1.1
Host: 你的域名
Authorization: Bearer ieyqw0x9nngzukrrmivx84hj7l2xkr1t
Accept: application/json
```

## 请求头 {#request-headers}

Header | 是否必填 | 示例值 | 说明
--- | --- | --- | ---
`Content-Type` | `POST` JSON 请求建议设置 | `application/json; charset=utf-8` | 文件上传接口除外
`Accept` | 否 | `application/json` | 建议设置
`Request-Id` | 否 | `01J8Z9K2M3N4P5Q6R7S8T9V0W1` | 自定义追踪 ID；服务端会过滤换行并将长度限制为 128 字符

> 认证头见上方 [认证](#authentication)。

## 响应头 {#response-headers}

Header | 说明
--- | ---
`Request-Id` | 本次请求的追踪 ID，所有响应都会返回
`Location` | `201 Created` 时返回新资源的访问路径
`Retry-After` | `429` 限流时返回建议重试等待秒数

## 响应约定 {#response-conventions}

成功响应直接返回资源 JSON，不包含 `code`、`msg`、`data`。

::: details 查询成功的响应示例

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

```json
{
  "onlyName": "test_baidu",
  "title": "Baidu",
  "url": "https://www.baidu.com"
}
```

:::

::: details 创建成功的响应示例

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /openapi/v2/itemCards?onlyName=test_baidu
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

```json
{
  "onlyName": "test_baidu",
  "title": "Baidu",
  "url": "https://www.baidu.com"
}
```

:::

成功状态码：

- `200 OK`：查询、更新、动作。
- `201 Created`：创建和上传，同时返回 `Location`。

错误响应的 `Content-Type` 为 `application/problem+json`，字段和错误类型见 [错误响应规范](./error_code.md)。

::: details 错误响应示例

```http
HTTP/1.1 404 Not Found
Content-Type: application/problem+json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

```json
{
  "type": "/openapi/v2/problems/NOT_FOUND",
  "reason": "NOT_FOUND",
  "title": "Resource not found",
  "status": 404,
  "detail": "Item 'test_baidu' does not exist in the current account.",
  "instance": "/openapi/v2/itemCards"
}
```

:::

## 接口一览 {#endpoint-list}

分类 | 方法 | 接口 | 路径
--- | --- | --- | ---
卡片 | `GET` | 查询卡片 | `/openapi/v2/itemCards?id={id}` 或 `?onlyName={onlyName}`
卡片 | `POST` | 创建卡片 | `/openapi/v2/itemCards`
卡片 | `POST` | 更新卡片 | `/openapi/v2/itemCards:update`
卡片 | `POST` | 批量更新卡片 | `/openapi/v2/itemCards:batchUpdate`
卡片 | `POST` | 解析地址信息 | `/openapi/v2/siteInfo:resolve`
分组 | `GET` | 查询分组 | `/openapi/v2/itemCardGroups?id={id}` 或 `?onlyName={onlyName}`；不传时返回列表
分组 | `GET` | 查询分组内卡片 | `/openapi/v2/itemCardGroups/itemCards?id={id}`
分组 | `POST` | 创建分组 | `/openapi/v2/itemCardGroups`
分组 | `POST` | 更新分组 | `/openapi/v2/itemCardGroups:update`
搜索引擎 | `POST` | 添加搜索引擎 | `/openapi/v2/searchEngines`
图库 | `GET` | 查询图库文件 | `/openapi/v2/gallery?scope=private&keyword={keyword}`（`scope=public` 查询公共图库）
图库 | `POST` | 上传图库文件 | `/openapi/v2/gallery/uploads`
图库 | `POST` | 上传公共图库文件 | `/openapi/v2/publicGallery/uploads`
备份 | `POST` | 导出备份 | `/openapi/v2/backup:export`
其他 | `GET` | 获取当前用户 | `/openapi/v2/me`
其他 | `GET` | 获取版本号 | `/openapi/v2/version`
其他 | `GET` | 查询 Pro 授权 | `/openapi/v2/proAuth`

> 卡片与分组查询接口使用 `id` 或 `onlyName` 定位；更新接口在请求体中使用 `id` 或 `onlyName` 定位。两者二选一，同时提供时返回 `400 INVALID_ARGUMENT`。卡片、分组和私人图库的查询与修改限定在 token 对应账号内，非本人资源返回 `404 NOT_FOUND`；图库查询通过 `scope=private|public` 选择图库范围。

> 公共图库文件查询使用有效 token 即可；公共图库上传和导出备份需要实例 PRO 授权，且 token 对应账号必须是管理员角色。

## 与 V1 的关系 {#v1-relation}

V2 是独立 API，路径、认证头、响应结构和错误模型都与 V1 不同。V1 仍保留在 `/openapi/v1`，V2 客户端需按本文调整。
