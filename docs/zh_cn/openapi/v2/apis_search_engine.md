---
outline: [1,2]
---

# 搜索引擎 {#search-engine}

搜索引擎接口用于向当前 token 对应账号的搜索框模块配置中追加自定义搜索引擎。内置 Google/Bing 始终存在且排在列表前面，新增项固定为自定义引擎。

## 添加搜索引擎 {#add-search-engine}

::: warning 非 PRO 授权受限说明
非 PRO 实例最多保留 4 个搜索引擎（含内置 Google/Bing）。超出后返回 `403 PRO_LICENSE_REQUIRED`。
:::

```http
POST /openapi/v2/searchEngines
Authorization: Bearer <token>
Content-Type: application/json
```

### 请求参数 {#add-search-engine-params}

参数名 | 示例值 | 必填 | 说明
--- | --- | --- | ---
`iconSrc` | `/uploads/2026/12/9/duck.svg` | 是 | 图标地址，最多 `2048` 个字符；不接受 `data:` 开头的 base64 图片
`title` | `DuckDuckGo` | 是 | 引擎名称，最多 `50` 个字符
`url` | `https://duckduckgo.com/?q=%s` | 是 | 搜索地址，必须是绝对 `http` 或 `https` URL，最多 `2048` 个字符；支持 `%s` 关键字占位符
`key` | `duckduckgo` | 否 | 引擎标识，最多 `100` 个字符；不传时服务端生成 15 位唯一 key；与已有 key 重复时返回 `409`
`sort` | `2` | 否 | 排序值，必须为非负整数；不传时取当前最大 `sort + 1`
`isDefault` | `false` | 否 | 只允许传 `false`；新增项始终是自定义引擎

::: details curl 示例

```bash
curl -X POST 'https://你的域名/openapi/v2/searchEngines' \
  -H 'Authorization: Bearer ieyqw0x9nngzukrrmivx84hj7l2xkr1t' \
  -H 'Content-Type: application/json' \
  -d '{
    "iconSrc": "/uploads/2026/12/9/duck.svg",
    "title": "DuckDuckGo",
    "url": "https://duckduckgo.com/?q=%s",
    "key": "duckduckgo"
  }'
```

:::

### 成功响应 {#add-search-engine-response}

```http
HTTP/1.1 201 Created
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

响应体是新增的搜索引擎对象：

参数名 | 示例值 | 说明
--- | --- | ---
`iconSrc` | `/uploads/2026/12/9/duck.svg` | 图标地址
`title` | `DuckDuckGo` | 引擎名称
`url` | `https://duckduckgo.com/?q=%s` | 搜索地址
`key` | `duckduckgo` | 引擎标识
`isDefault` | `false` | 是否为内置默认引擎；新增项固定为 `false`
`sort` | `2` | 排序值

```json
{
  "iconSrc": "/uploads/2026/12/9/duck.svg",
  "title": "DuckDuckGo",
  "url": "https://duckduckgo.com/?q=%s",
  "key": "duckduckgo",
  "isDefault": false,
  "sort": 2
}
```

服务端会把新增项写入 `module-deskModuleSearchBox` 配置的 `searchEngineList`，并保留原有 `currentSearchEngine` 和 `newWindowOpen`。内置 Google/Bing 会始终保留在列表前面。

### 错误响应 {#add-search-engine-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`INVALID_ARGUMENT` | `400` | 请求体不是合法 JSON 对象
`UNAUTHENTICATED` | `401` | Authorization 头缺失或格式错误，或 token 无效/已刷新
`PRO_LICENSE_REQUIRED` | `403` | 非 PRO 实例尝试添加超过 4 个搜索引擎
`ALREADY_EXISTS` | `409` | `key` 与当前账号已有引擎重复
`VALIDATION_FAILED` | `422` | 字段校验失败，详见 `violations`
`INTERNAL_ERROR` | `500` | 读取或保存搜索引擎配置失败
