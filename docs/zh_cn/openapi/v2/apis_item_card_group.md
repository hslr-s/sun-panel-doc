---
outline: [1,2]
---

# 图标卡片分组 {#item-card-groups}

通过本章接口可以查询、创建、更新分组，以及查询单个分组内的图标卡片。所有操作仅针对当前 OpenAPI token 对应账号下的分组。

## 通用字段 {#common-fields}

参数名 | 示例值 | 类型 | 说明
--- | --- | --- | ---
`title` | `Group 1` | String | 分组标题
`onlyName` | `group1` | String | 分组唯一标识
`description` | - | String | 分组描述
`sort` | `0` | Int | 排序值，数值越小越靠前
`publicVisitHide` | `false` | Boolean | 公开模式下是否隐藏该分组
`hidden` | `false` | Boolean | 是否隐藏分组，为 `true` 时导航页不显示该分组
`style.showTitle` | `true` | Boolean | 分组样式：是否显示分组标题

> `hidden` 是分组顶层独立布尔字段，默认 `false`，为 `true` 时导航页不显示该分组且不受公开模式影响；它与 `publicVisitHide` 相互独立，OpenAPI 可正常读写。

> 取值约束：布尔字段（`publicVisitHide`、`hidden`、`style.showTitle`）必须是 JSON 布尔值 `true` / `false`；`title` 最多 50 个字符，`description` 最多 1000 个字符，`onlyName` 最多 50 个字符。取值或长度不符合约束时返回 `422 VALIDATION_FAILED`，布尔字段传了非布尔值按请求体格式错误返回 `400 INVALID_ARGUMENT`。

### 分组样式 style {#group-style}

字段 | 示例值 | 类型 | 说明
--- | --- | --- | ---
`showTitle` | `true` | Boolean | 是否显示分组标题，默认 `true`

```json
{
  "showTitle": true
}
```

## 查询分组 {#query-group}

```http
GET /openapi/v2/itemCardGroups
GET /openapi/v2/itemCardGroups?id=45
GET /openapi/v2/itemCardGroups?onlyName=group1
```

### 查询参数 {#query-group-params}

参数名 | 示例值 | 必填 | 说明
--- | --- | --- | ---
`id` | `45` | 否 | 分组 ID，与 `onlyName` 二选一
`onlyName` | `group1` | 否 | 分组唯一标识，与 `id` 二选一

::: warning 定位规则
`id` 与 `onlyName` 必须且只能提供其中一个：同时提供时返回 `400 INVALID_ARGUMENT`；两者都不提供时返回当前账号的全部分组。
:::

### 单个分组响应 {#single-group-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

```json
{
  "id": 45,
  "onlyName": "group1",
  "title": "Group 1",
  "description": "我的分组",
  "sort": 0,
  "publicVisitHide": false,
  "hidden": false,
  "style": {
    "showTitle": true
  }
}
```

响应字段与 [创建分组](#create-group) 的请求体一致，另含以下只读字段：

参数名 | 示例值 | 类型 | 说明
--- | --- | --- | ---
`id` | `45` | Int | 分组 ID
`onlyName` | `group1` | String | 分组唯一标识

### 错误响应 {#query-group-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`INVALID_ARGUMENT` | `400` | `id` 与 `onlyName` 同时提供，或 `id` 不是正整数
`UNAUTHENTICATED` | `401` | Authorization 头缺失或格式错误，或 token 无效/已刷新
`NOT_FOUND` | `404` | 分组不存在或不属于当前账号

### 列表响应（未传定位参数） {#list-group-response}

响应体是分组数组，字段同 [单个分组响应](#single-group-response)。

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

```json
[
  {
    "id": 45,
    "onlyName": "group1",
    "title": "Group 1",
    "description": "我的分组",
    "sort": 0,
    "publicVisitHide": false,
    "hidden": false,
    "style": { "showTitle": true }
  },
  {
    "id": 46,
    "onlyName": "group2",
    "title": "Group 2",
    "description": "",
    "sort": 10,
    "publicVisitHide": true,
    "hidden": false,
    "style": { "showTitle": true }
  }
]
```

### 错误响应 {#list-group-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`UNAUTHENTICATED` | `401` | Authorization 头缺失或格式错误，或 token 无效/已刷新

## 查询分组内卡片 {#query-group-cards}

::: warning 非 PRO 授权受限说明
每 30 分钟最多可调用 10 次本 API 
:::

只查询一个分组下的卡片，不返回其他分组的数据。只返回普通卡片，不返回 Docker / 容器 / 微应用卡片。卡片按 `sort`、创建时间升序返回。

```http
GET /openapi/v2/itemCardGroups/itemCards?id=45
```

### 查询参数 {#query-group-cards-params}

参数名 | 示例值 | 必填 | 说明
--- | --- | --- | ---
`id` | `45` | 是 | 分组 ID

### 成功响应 {#query-group-cards-response}

响应体是 `Array<ItemResp>`，只包含普通卡片，字段见 [图标卡片 · 查询卡片](./apis_item_card.md#query-card)。

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

```json
[
  {
    "id": 123,
    "onlyName": "test_baidu",
    "title": "Baidu",
    "url": "https://www.baidu.com",
    "icon": {
      "type": "imageUrl",
      "src": "/uploads/2026/12/5/favicon.ico"
    },
    "cardSize": "2x2",
    "showTitle": true,
    "itemCardGroupId": 45
  }
]
```

### 错误响应 {#query-group-cards-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`INVALID_ARGUMENT` | `400` | `id` 缺失或不是正整数
`NOT_FOUND` | `404` | 分组不存在或不属于当前账号
`ITEM_CARD_GROUP_ITEMS_RATE_LIMIT_NON_PRO` | `429` | 实例 PRO 授权未生效时，每账号每 30 分钟超过 10 次

## 创建分组 {#create-group}

```http
POST /openapi/v2/itemCardGroups
Content-Type: application/json
```

### 请求体 {#create-group-body}

参数名 | 示例值 | 必填 | 说明
--- | --- | --- | ---
`title` | `Group 1` | 是 | 分组标题
`onlyName` | `group1` | 否 | 唯一标识；不传时留空，后续需通过 `id` 定位
`description` | - | 否 | 分组描述
`sort` | `0` | 否 | 排序值
`publicVisitHide` | `false` | 否 | 公开模式下是否隐藏，默认 `false`
`hidden` | `false` | 否 | 是否隐藏分组，为 `true` 时导航页不显示，默认 `false`
`style` | - | 否 | 分组样式，结构见 [分组样式 style](#group-style)

::: details 请求示例

```json
{
  "title": "Group 1",
  "onlyName": "group1",
  "description": "我的分组",
  "sort": 0,
  "publicVisitHide": false,
  "hidden": false,
  "style": { "showTitle": true }
}
```

:::

### 成功响应 {#create-group-response}

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /openapi/v2/itemCardGroups?onlyName=group1
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

未传 `onlyName` 时，`Location` 为 `/openapi/v2/itemCardGroups?id=45`。

响应体字段与 [查询分组](#query-group) 一致。

### 错误响应 {#create-group-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`INVALID_ARGUMENT` | `400` | 请求体格式错误
`ALREADY_EXISTS` | `409` | `onlyName` 已存在
`VALIDATION_FAILED` | `422` | `title` 缺失或字段值不合法

## 更新分组 {#update-group}

只需要提交要修改的字段。分组定位信息放在请求体中，`id` 与 `onlyName` 必须且只能提供其中一个；`onlyName` 仅用于定位，不能被修改。

```http
POST /openapi/v2/itemCardGroups:update
Content-Type: application/json
```

### 请求体 {#update-group-body}

参数名 | 示例值 | 必填 | 说明
--- | --- | --- | ---
`id` | `45` | 否 | 分组 ID，与 `onlyName` 二选一
`onlyName` | `group1` | 否 | 分组唯一标识，与 `id` 二选一；仅用于定位
`title` | `Group 1` | 否 | 分组标题
`description` | - | 否 | 分组描述
`sort` | `0` | 否 | 排序值
`publicVisitHide` | `false` | 否 | 公开模式下是否隐藏
`hidden` | `false` | 否 | 是否隐藏分组，为 `true` 时导航页不显示
`style` | - | 否 | 分组样式，结构见 [分组样式 style](#group-style)

::: details 请求示例

```json
{
  "id": 45,
  "title": "My Group",
  "publicVisitHide": true,
  "hidden": false,
  "style": { "showTitle": false }
}
```

:::

### 成功响应 {#update-group-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

响应体字段与 [查询分组](#query-group) 一致。

### 错误响应 {#update-group-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`INVALID_ARGUMENT` | `400` | 请求体格式错误，或同时提供了 `id` 与 `onlyName`
`UNAUTHENTICATED` | `401` | Authorization 头缺失或格式错误，或 token 无效/已刷新
`NOT_FOUND` | `404` | 分组不存在或不属于当前账号
`VALIDATION_FAILED` | `422` | `id` / `onlyName` 均未提供，或字段值不合法
