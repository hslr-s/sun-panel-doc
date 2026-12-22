---
outline: [1,2]
---

# 图标卡片 {#item-cards}

通过本章接口可以查询、创建、更新图标卡片，以及解析一个地址的图标与标题信息。所有写入操作均使用 `POST`。

## 通用字段 {#common-fields}

以下字段在 `POST /itemCards` 和 `POST /itemCards:update` 中通用，OpenAPI 查询与响应中均返回。

### 卡片尺寸 cardSize {#card-size}

取值 | 含义
--- | ---
`1x1` | 1x1（默认）
`1x2` | 1x2
`2x2` | 2x2

::: info
本接口操作的是普通卡片，只支持上述三种尺寸。容器卡片和微应用卡片支持的其他尺寸不适用于本接口。
:::

### 打开方式 openMethod {#open-method}

取值 | 含义
--- | ---
`currentTab` | 当前标签页打开（默认值）
`newTab` | 新标签页打开
`modal` | 浮层弹窗打开

### 图标信息 icon {#icon}

属性名 | 示例值 | 类型 | 说明
--- | --- | --- | ---
`type` | `imageUrl` | String | 图标类型：`text` 文字、`imageUrl` 图片地址、`onlineIcon` 在线图标名
`src` | `https://xxx.cc/favicon.ico` | String | `type=imageUrl` 时为图片 URL；`type=text`、`type=onlineIcon` 时可为空
`text` | `-` | String | `type=text` 时显示的文字；`type=onlineIcon` 时为在线图标名（如 `mdi:home`）
`svgShrink` | `false` | Boolean | SVG 图标是否缩小显示。`true` 按 `0.7` 缩放渲染，`false` 保持原始大小，默认 `false`

> 兼容写法：仍可传 `iconUrl`（字符串），等价于 `icon: { "type": "imageUrl", "src": iconUrl }`。同时传入时优先使用 `icon`。

> `type=onlineIcon` 的在线图标名放在 `text`，`src` 留空；图标名参考 Iconify 命名，如：

```json
{
  "type": "onlineIcon",
  "src": "",
  "text": "mdi:home"
}
```

图标完整示例：

```json
{
  "type": "imageUrl",
  "src": "https://xxx.cc/favicon.ico",
  "text": "",
  "svgShrink": false
}
```

### 自定义地址 customUrls {#custom-urls}

元素结构：

字段 | 示例值 | 类型 | 说明
--- | --- | --- | ---
`name` | `备用地址` | String | 地址名称
`url` | `https://xxx.cc/app` | String | 地址

```json
[
  {
    "name": "备用地址",
    "url": "https://xxx.cc/app"
  }
]
```

### 其他字段 {#other-card-fields}

参数名 | 示例值 | 类型 | 说明
--- | --- | --- | ---
`showTitle` | `true` | Boolean | 是否显示标题，默认 `true`
`showDescription` | `false` | Boolean | 是否显示描述信息，默认 `false`
`background` | `""` | String | 卡片背景颜色，支持 CSS 颜色值；空字符串表示使用默认背景
`textColor` | `""` | String | 文字颜色，空字符串表示自动取色
`customUrls` | `[]` | Array | 自定义地址列表，元素结构见 [自定义地址 customUrls](#custom-urls)
`remarks` | `""` | String | 备注信息，OpenAPI 响应中返回
`sort` | `0` | Int | 卡片排序值，数值越小越靠前；创建时不传默认排到末尾，更新时不传保持原值

> 取值约束：
> - 布尔字段（`showTitle`、`showDescription`、`icon.svgShrink`）必须是 JSON 布尔值 `true` / `false`，不接受 `0` / `1` 或字符串。
> - `cardSize`、`openMethod`、`icon.type` 使用上文列出的字符串枚举；`icon.type` 不传时按 `imageUrl` 处理。
> - `title` 最多 50 个字符，`description` 最多 1000 个字符，`onlyName` 最多 200 个字符。
>
> 取值或长度不符合约束时返回 `422 VALIDATION_FAILED`；布尔字段传了非布尔值按请求体格式错误返回 `400 INVALID_ARGUMENT`。

## 查询卡片 {#query-card}
::: warning 非 PRO 授权受限说明
每 30 分钟最多可调用 100 次本 API 
:::

```http
GET /openapi/v2/itemCards?id=123
GET /openapi/v2/itemCards?onlyName=test_baidu
```

### 查询参数 {#query-card-params}

参数名 | 示例值 | 必填 | 说明
--- | --- | --- | ---
`id` | `123` | 否 | 卡片 ID，与 `onlyName` 二选一
`onlyName` | `test_baidu` | 否 | 卡片唯一标识，与 `id` 二选一

::: warning 定位规则
必须且只能提供 `id` 或 `onlyName` 之一：两者都传或都不传时返回 `400 INVALID_ARGUMENT`。
:::

### 成功响应 {#query-card-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

```json
{
  "id": 123,
  "onlyName": "test_baidu",
  "icon": {
    "type": "imageUrl",
    "src": "/uploads/2026/12/5/favicon.ico",
    "text": "",
    "svgShrink": false
  },
  "iconUrl": "/uploads/2026/12/5/favicon.ico",
  "title": "Baidu",
  "url": "https://www.baidu.com",
  "lanUrl": "",
  "description": "",
  "cardSize": "2x2",
  "showTitle": true,
  "showDescription": false,
  "background": "#2a2a2a6b",
  "openMethod": "currentTab",
  "textColor": "",
  "customUrls": [],
  "remarks": "个人备注",
  "itemCardGroupId": 40,
  "itemCardGroupOnlyName": "neizhi-app",
  "sort": 3
}
```

响应字段与 [创建卡片](#create-card) 的请求体一致，另含以下只读字段：

参数名 | 示例值 | 类型 | 说明
--- | --- | --- | ---
`id` | `123` | Int | 卡片 ID
`onlyName` | `test_baidu` | String | 卡片唯一标识
`iconUrl` | `/uploads/2026/12/5/favicon.ico` | String | 图标地址，与 `icon.src` 一致
`itemCardGroupOnlyName` | `neizhi-app` | String | 所属分组唯一标识

### 错误响应 {#query-card-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`INVALID_ARGUMENT` | `400` | `id` / `onlyName` 未提供或同时提供，或 `id` 不是正整数
`UNAUTHENTICATED` | `401` | Authorization 头缺失或格式错误，或 token 无效/已刷新
`NOT_FOUND` | `404` | 卡片不存在或不属于当前账号

## 查询组内所有的卡片 {#query-group-cards-redirect}

查询某个分组下的全部普通卡片，请使用分组接口：

```http
GET /openapi/v2/itemCardGroups/itemCards?id={id}
```

参数、响应示例与限流说明见 [图标卡片分组 · 查询分组内卡片](./apis_item_card_group.md#query-group-cards)。

## 创建卡片 {#create-card}

::: warning 非 PRO 授权受限说明
每 30 分钟最多可调用 50 次本 API 
:::

```http
POST /openapi/v2/itemCards
Content-Type: application/json
```

### 请求体 {#create-card-body}

参数名 | 示例值 | 必填 | 说明
--- | --- | --- | ---
`onlyName` | `test_baidu` | 否 | 唯一标识；不传时留空，后续需通过 `id` 定位
`iconUrl` | `https://xxx.cc/favicon.ico` | 否 | 图标地址，兼容写法
`icon` | - | 否 | 图标信息，见 [图标信息](#icon)
`title` | `Baidu` | 否 | 标题
`url` | `https://www.baidu.com` | 是 | 地址
`lanUrl` | - | 否 | 内网地址
`description` | - | 否 | 描述信息
`cardSize` | `2x2` | 否 | 卡片尺寸，默认 `1x1`
`showTitle` | `true` | 否 | 是否显示标题
`showDescription` | `false` | 否 | 是否显示描述信息，默认 `false`
`background` | `#2a2a2a6b` | 否 | 卡片背景颜色
`openMethod` | `currentTab` | 否 | 打开方式，默认 `currentTab`
`textColor` | `#FFFFFF` | 否 | 文字颜色
`customUrls` | - | 否 | 自定义地址列表
`remarks` | - | 否 | 备注信息
`itemCardGroupId` | `100` | 否 | 分组 ID
`sort` | `0` | 否 | 排序值，数值越小越靠前；不传默认排到末尾

::: details 请求示例

```json
{
  "onlyName": "test_baidu",
  "icon": {
    "type": "imageUrl",
    "src": "https://xxx.cc/favicon.ico",
    "text": "",
    "svgShrink": false
  },
  "title": "Baidu",
  "url": "https://www.baidu.com",
  "cardSize": "2x2",
  "showTitle": true,
  "showDescription": false,
  "background": "#2a2a2a6b",
  "openMethod": "currentTab",
  "textColor": "",
  "customUrls": [
    { "name": "备用地址", "url": "https://www.baidu.com/app" }
  ],
  "remarks": "个人备注",
  "itemCardGroupId": 100,
  "sort": 3
}
```

:::

### 成功响应 {#create-card-response}

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /openapi/v2/itemCards?onlyName=test_baidu
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

未传 `onlyName` 时，`Location` 为 `/openapi/v2/itemCards?id=123`。

响应体字段与 [查询卡片](#query-card) 一致。

### 错误响应 {#create-card-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`INVALID_ARGUMENT` | `400` | 请求体格式错误
`NOT_FOUND` | `404` | 指定的分组不存在
`ALREADY_EXISTS` | `409` | `onlyName` 已存在
`VALIDATION_FAILED` | `422` | 必填字段缺失或字段值不合法

## 更新卡片 {#update-card}

::: warning 非 PRO 授权受限说明
每 30 分钟最多可调用 50 次本 API 
:::

只需要提交要修改的字段。卡片定位信息放在请求体中，`id` 与 `onlyName` 必须且只能提供其中一个；`onlyName` 仅用于定位，不能被修改。

```http
POST /openapi/v2/itemCards:update
Content-Type: application/json
```

### 请求体 {#update-card-body}

参数名 | 示例值 | 必填 | 说明
--- | --- | --- | ---
`id` | `123` | 否 | 卡片 ID，与 `onlyName` 二选一
`onlyName` | `test_baidu` | 否 | 卡片唯一标识，与 `id` 二选一；仅用于定位
其他字段 | - | 否 | 同 [创建卡片](#create-card) 的请求体，但不包含 `id`、`onlyName`

::: details 请求示例

```json
{
  "id": 123,
  "title": "Baidu",
  "cardSize": "2x2",
  "showTitle": false,
  "showDescription": true,
  "background": "#2a2a2a6b",
  "openMethod": "modal",
  "textColor": "#FFFFFF",
  "remarks": "个人备注",
  "sort": 3
}
```

:::

### 成功响应 {#update-card-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

响应体字段与 [查询卡片](#query-card) 一致。

### 错误响应 {#update-card-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`INVALID_ARGUMENT` | `400` | 请求体格式错误，或同时提供了 `id` 与 `onlyName`
`UNAUTHENTICATED` | `401` | Authorization 头缺失或格式错误，或 token 无效/已刷新
`NOT_FOUND` | `404` | 卡片或指定的分组不存在
`VALIDATION_FAILED` | `422` | `id` / `onlyName` 均未提供，或字段值不合法

## 批量更新卡片 {#batch-update-cards}

::: warning 非 PRO 授权受限说明
每 30 分钟最多可调用 20 次本 API
:::

每次调用的 `items` 数量不限。将多个更新请求合并为一次调用。单个卡片的失败不会中断其他卡片的更新。

```http
POST /openapi/v2/itemCards:batchUpdate
Content-Type: application/json
```

### 请求体 {#batch-update-body}

参数名 | 示例值 | 必填 | 说明
--- | --- | --- | ---
`items` | - | 是 | 卡片数组，至少包含 1 项
`items[].id` | `123` | 否 | 要更新的卡片 ID，与 `items[].onlyName` 二选一
`items[].onlyName` | `test_baidu` | 否 | 要更新的卡片唯一标识，与 `items[].id` 二选一
`items[]` 其他字段 | - | 否 | 同 [更新卡片](#update-card) 的请求体字段

::: warning 定位规则
每一项必须且只能提供 `id` 或 `onlyName` 之一：两者都传时该项返回 `INVALID_ARGUMENT`，都不传时返回 `VALIDATION_FAILED`。单项定位失败不影响其他项。
:::

::: details 请求示例

```json
{
  "items": [
    {
      "onlyName": "test_baidu",
      "title": "Baidu",
      "url": "https://www.baidu.com",
      "cardSize": "2x2",
      "showTitle": true,
      "sort": 5
    },
    {
      "id": 124,
      "title": "GitHub",
      "itemCardGroupId": 100
    }
  ]
}
```

:::

### 成功响应 {#batch-update-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

```json
{
  "successCount": 1,
  "failCount": 1,
  "failItems": [
    {
      "id": 124,
      "reason": "NOT_FOUND",
      "detail": "The item card does not exist in the current account."
    }
  ]
}
```

`failItems` 字段：

参数名 | 说明
--- | ---
`id` | 失败项的卡片 ID；通过 `id` 定位时返回
`onlyName` | 失败项的卡片唯一标识；通过 `onlyName` 定位时返回
`reason` | 失败原因，取值与其他接口错误响应一致：`INVALID_ARGUMENT`、`NOT_FOUND`、`ALREADY_EXISTS`、`VALIDATION_FAILED`、`INTERNAL_ERROR`
`detail` | 失败详情

> 只要整体请求能被解析并执行，顶层状态码就是 `200`。逐项失败通过 `failItems` 返回，`reason` 使用与错误响应相同的稳定标识。

### 错误响应 {#batch-update-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`INVALID_ARGUMENT` | `400` | 请求体格式错误
`VALIDATION_FAILED` | `422` | `items` 为空，或某项 `id` / `onlyName` 都未提供

## 解析地址信息 {#resolve-site-info}

请求目标地址并解析站点图标与标题等元信息，只返回解析结果。

::: warning 非 PRO 授权受限说明
每 30 分钟最多可调用 20 次本 API。
:::

```http
POST /openapi/v2/siteInfo:resolve
Content-Type: application/json
```

### 请求体 {#resolve-site-info-body}

参数名 | 示例值 | 必填 | 说明
--- | --- | --- | ---
`url` | `https://xxx.cc` | 是 | 目标站点地址，必须包含 `http://` 或 `https://`

::: details 请求示例

```json
{
  "url": "https://xxx.cc"
}
```

:::

### 成功响应 {#resolve-site-info-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

图标地址可能解析到多个候选，`faviconList` 返回完整数组，`iconUrl` 只是其中推荐使用的第一个。

参数名 | 示例值 | 说明
--- | --- | ---
`title` | `xxx - Home` | 站点标题，优先取 `og:title`，其次取 `<title>`
`description` | `example site` | 站点描述
`host` | `xxx.cc` | 站点域名
`iconUrl` | `https://xxx.cc/favicon.ico` | String，推荐图标地址，取自 `faviconList` 第一项
`faviconList` | - | Array&lt;String&gt;，解析到的全部候选图标地址；没有候选时回退为 `协议://域名/favicon.ico`

```json
{
  "title": "xxx - Home",
  "description": "example site",
  "host": "xxx.cc",
  "iconUrl": "https://xxx.cc/favicon.ico",
  "faviconList": [
    "https://xxx.cc/favicon.ico",
    "https://xxx.cc/static/logo.png"
  ]
}
```

### 错误响应 {#resolve-site-info-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`INVALID_SITE_URL` | `400` | URL 格式不合法
`VALIDATION_FAILED` | `422` | `url` 缺失
`SITE_INFO_FETCH_FAILED` | `502` | 目标站点无法访问或解析失败
