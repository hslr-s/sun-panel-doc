# 错误响应规范 {#error-code}

OpenAPI V2 的错误响应遵循 RFC 9457 `Problem Details` 风格。`Content-Type` 固定为 `application/problem+json`，HTTP 状态码表达错误类别，`type` / `reason` 提供稳定的机器可读标识。

> [!IMPORTANT]
> 客户端应基于 `status` 和 `type` / `reason` 做判断；`detail` 仅用于展示。

## Problem Details 字段 {#problem-details-fields}

字段 | 类型 | 是否必填 | 说明
--- | --- | --- | ---
`type` | String | 是 | 错误类型的 URI reference，稳定的主标识符。V2 使用路径式写法 `/openapi/v2/problems/{REASON}`，不写域名，也不使用 `urn:` 形式
`reason` | String | 是 | 简短错误标识，`UPPER_SNAKE_CASE`，便于客户端枚举处理
`title` | String | 是 | 面向人的简短标题，不用于程序判断
`status` | Int | 是 | HTTP 状态码，与响应行的状态码一致
`detail` | String | 否 | 面向人的详细说明，**不得作为程序判断依据**
`instance` | String | 是 | 错误发生的请求路径，例如 `/openapi/v2/itemCards`
`violations` | Array | 否 | 字段级校验错误列表
`retryAfter` | Int | 否 | 建议重试等待秒数；`429` 时还会返回 `Retry-After` 响应头

### violations 字段 {#violations-field}

字段 | 类型 | 说明
--- | --- | ---
`field` | String | 出错字段名，例如 `url`、`items[0].title`
`reason` | String | 字段级错误标识，例如 `REQUIRED`、`INVALID`
`detail` | String | 面向人的字段错误说明

## 错误响应示例 {#error-response-example}

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

```json
{
  "type": "/openapi/v2/problems/VALIDATION_FAILED",
  "reason": "VALIDATION_FAILED",
  "title": "Validation failed",
  "status": 422,
  "detail": "One or more fields are invalid.",
  "instance": "/openapi/v2/itemCards",
  "violations": [
    {
      "field": "url",
      "reason": "REQUIRED",
      "detail": "url is required."
    },
    {
      "field": "cardSize",
      "reason": "INVALID",
      "detail": "cardSize must be one of 1x1, 1x2 or 2x2."
    }
  ]
}
```

## 错误类型一览 {#error-types}

> `type` 按 `reason` 推导：`/openapi/v2/problems/{REASON}`。例如 `NOT_FOUND` 对应 `/openapi/v2/problems/NOT_FOUND`。

### 认证与权限 {#auth-errors}

- `UNAUTHENTICATED` · `401`：Authorization 头缺失或格式不是 Bearer，或 token 无效/已刷新。不要重试。
- `PERMISSION_DENIED` · `403`：当前账号无权限执行该操作，例如非管理员账号上传公共图库。不要重试。
- `PRO_LICENSE_REQUIRED` · `403`：实例 PRO 授权未开通或已过期，例如公共图库上传。不要重试。

### 请求与资源 {#request-resource-errors}

- `INVALID_ARGUMENT` · `400`：请求参数格式错误，例如 JSON 无法解析，或 `id` 与 `onlyName` 同时提供。不要重试。
- `METHOD_NOT_ALLOWED` · `405`：`:update`、`:batchUpdate`、`:resolve`、`:export` 等冒号动作接口收到非 `POST` 请求时返回，响应包含 `Allow: POST`。其他路径方法不匹配返回 `404 NOT_FOUND`。不要重试。
- `INVALID_SITE_URL` · `400`：地址不是合法的 http/https URL。不要重试。
- `NOT_FOUND` · `404`：卡片、分组或资源不存在，或不属于当前账号。不要重试。
- `ALREADY_EXISTS` · `409`：`onlyName` 已存在，或添加搜索引擎时 `key` 与当前账号已有引擎重复。不要重试。
- `VALIDATION_FAILED` · `422`：字段语义校验失败，详见 `violations`。不要重试。
- `UNSUPPORTED_FILE_FORMAT` · `422`：上传文件扩展名不受支持。不要重试。

### 限流与服务端错误 {#rate-limit-server-errors}

- `GALLERY_UPLOAD_RATE_LIMIT_NON_PRO` · `429`：实例 PRO 授权未生效时，私人图库上传超过每账号每 30 分钟 10 次限制。按 `retryAfter` 等待后重试。
- `ITEM_CARD_READ_RATE_LIMIT_NON_PRO` · `429`：实例 PRO 授权未生效时，查询卡片超过每账号每 30 分钟 100 次限制。按 `retryAfter` 等待后重试。
- `ITEM_CARD_CREATE_RATE_LIMIT_NON_PRO` · `429`：实例 PRO 授权未生效时，创建卡片超过每账号每 30 分钟 50 次限制。按 `retryAfter` 等待后重试。
- `ITEM_CARD_UPDATE_RATE_LIMIT_NON_PRO` · `429`：实例 PRO 授权未生效时，更新卡片超过每账号每 30 分钟 50 次限制。按 `retryAfter` 等待后重试。
- `ITEM_CARD_BATCH_RATE_LIMIT_NON_PRO` · `429`：实例 PRO 授权未生效时，批量更新卡片超过每账号每 30 分钟 20 次限制。按 `retryAfter` 等待后重试。
- `SITE_INFO_RESOLVE_RATE_LIMIT_NON_PRO` · `429`：实例 PRO 授权未生效时，解析地址信息超过每账号每 30 分钟 20 次限制。按 `retryAfter` 等待后重试。
- `ITEM_CARD_GROUP_ITEMS_RATE_LIMIT_NON_PRO` · `429`：实例 PRO 授权未生效时，查询分组内卡片超过每账号每 30 分钟 10 次限制。按 `retryAfter` 等待后重试。
- `UPLOAD_FAILED` · `500`：服务端保存文件失败。可有限次数重试。
- `BACKUP_FAILED` · `500`：创建备份文件失败。可有限次数重试。
- `INTERNAL_ERROR` · `500`：服务端内部错误。可有限次数重试。
- `SITE_INFO_FETCH_FAILED` · `502`：目标站点无法访问或解析失败。可有限次数重试。

> [!TIP]
> 限流按 OpenAPI token 对应的账号维度统计。实例 PRO 授权未生效时，各功能分别独立计数；实例 PRO 授权生效时不受以上限制。触发限流时同时返回 `Retry-After` 响应头和 `retryAfter` 字段。

## 客户端处理建议 {#client-handling}

```js
function handleProblem(status, problem, requestId) {
  switch (problem.reason) {
    case 'UNAUTHENTICATED':
      // 清理本地 token，提示重新登录或重新获取 token
      break
    case 'NOT_FOUND':
      // 提示资源不存在，不重试
      break
    case 'ALREADY_EXISTS':
      // 提示唯一标识冲突，不重试
      break
    case 'VALIDATION_FAILED':
      // 遍历 problem.violations 定位字段错误
      break
    case 'GALLERY_UPLOAD_RATE_LIMIT_NON_PRO':
      // 等待 problem.retryAfter 秒后重试
      break
    default:
      // 根据 status 和 requestId 上报或提示
      break
  }
}
```

> [!WARNING]
> `title` 和 `detail` 可能随版本调整措辞，客户端不得依赖其文本内容做逻辑判断。稳定依据是 `type`、`reason`、`status` 和 `violations[].field`。
