---
outline: [1,2]
---

# Icon card groups {#item-card-groups}

The endpoints in this chapter let you query, create, and update groups, as well as query the icon cards inside a single group. All operations apply only to groups under the account associated with the current OpenAPI token.

## Common fields {#common-fields}

Parameter | Example | Type | Description
--- | --- | --- | ---
`title` | `Group 1` | String | Group title
`onlyName` | `group1` | String | Unique group identifier
`description` | - | String | Group description
`sort` | `0` | Int | Sort value; smaller values appear first
`publicVisitHide` | `false` | Boolean | Whether to hide the group in public visit mode
`hidden` | `false` | Boolean | Whether to hide the group; when `true`, the navigation page does not show it
`style.showTitle` | `true` | Boolean | Group style: whether to show the group title

> `hidden` is an independent top-level Boolean field of the group, default `false`. When `true`, the navigation page does not show the group and it is unaffected by public visit mode; it is independent of `publicVisitHide`, and OpenAPI can read and write it normally.

> Value constraints: Boolean fields (`publicVisitHide`, `hidden`, `style.showTitle`) must be JSON booleans `true` / `false`; `title` is at most 50 characters, `description` at most 1000 characters, and `onlyName` at most 50 characters. A value or length that violates the constraints returns `422 VALIDATION_FAILED`; a non-boolean value in a Boolean field returns `400 INVALID_ARGUMENT` as a malformed request body.

### Group style style {#group-style}

Field | Example | Type | Description
--- | --- | --- | ---
`showTitle` | `true` | Boolean | Whether to show the group title, default `true`

```json
{
  "showTitle": true
}
```

## Query group {#query-group}

```http
GET /openapi/v2/itemCardGroups
GET /openapi/v2/itemCardGroups?id=45
GET /openapi/v2/itemCardGroups?onlyName=group1
```

### Query parameters {#query-group-params}

Parameter | Example | Required | Description
--- | --- | --- | ---
`id` | `45` | No | Group ID, mutually exclusive with `onlyName`
`onlyName` | `group1` | No | Unique group identifier, mutually exclusive with `id`

::: warning Locating rule
Exactly one of `id` and `onlyName` may be provided: providing both returns `400 INVALID_ARGUMENT`; providing neither returns all groups under the current account.
:::

### Single group response {#single-group-response}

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

The response fields match the request body of [Create group](#create-group), plus the following read-only fields:

Parameter | Example | Type | Description
--- | --- | --- | ---
`id` | `45` | Int | Group ID
`onlyName` | `group1` | String | Unique group identifier

### Error response {#query-group-errors}

Reason | HTTP status | Description
--- | --- | ---
`INVALID_ARGUMENT` | `400` | Both `id` and `onlyName` provided, or `id` is not a positive integer
`UNAUTHENTICATED` | `401` | Authorization header missing or malformed, or the token is invalid/refresh-revoked
`NOT_FOUND` | `404` | Group does not exist or does not belong to the current account

### List response (no locating parameter) {#list-group-response}

The response body is an array of groups, with the same fields as the [single group response](#single-group-response).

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

### Error response {#list-group-errors}

Reason | HTTP status | Description
--- | --- | ---
`UNAUTHENTICATED` | `401` | Authorization header missing or malformed, or the token is invalid/refresh-revoked

## Query cards in group {#query-group-cards}

::: warning Non-PRO licensing limit
At most 10 calls to this API per 30 minutes.
:::

Queries only the cards under one group and returns no data from other groups. Only regular cards are returned; Docker / container / micro-app cards are not. Cards are returned in ascending order of `sort` and creation time.

```http
GET /openapi/v2/itemCardGroups/itemCards?id=45
```

### Query parameters {#query-group-cards-params}

Parameter | Example | Required | Description
--- | --- | --- | ---
`id` | `45` | Yes | Group ID

### Success response {#query-group-cards-response}

The response body is `Array<ItemResp>` containing only regular cards; see [Icon cards · Query card](./apis_item_card.md#query-card) for the fields.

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

### Error response {#query-group-cards-errors}

Reason | HTTP status | Description
--- | --- | ---
`INVALID_ARGUMENT` | `400` | `id` missing or not a positive integer
`NOT_FOUND` | `404` | Group does not exist or does not belong to the current account
`ITEM_CARD_GROUP_ITEMS_RATE_LIMIT_NON_PRO` | `429` | When instance PRO licensing is not active, more than 10 calls per account per 30 minutes

## Create group {#create-group}

```http
POST /openapi/v2/itemCardGroups
Content-Type: application/json
```

### Request body {#create-group-body}

Parameter | Example | Required | Description
--- | --- | --- | ---
`title` | `Group 1` | Yes | Group title
`onlyName` | `group1` | No | Unique identifier; left empty when omitted, later located via `id`
`description` | - | No | Group description
`sort` | `0` | No | Sort value
`publicVisitHide` | `false` | No | Whether to hide in public visit mode, default `false`
`hidden` | `false` | No | Whether to hide the group; when `true`, the navigation page does not show it, default `false`
`style` | - | No | Group style, see [Group style style](#group-style) for the structure

::: details Request example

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

### Success response {#create-group-response}

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /openapi/v2/itemCardGroups?onlyName=group1
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

When `onlyName` is not passed, `Location` is `/openapi/v2/itemCardGroups?id=45`.

The response body fields match [Query group](#query-group).

### Error response {#create-group-errors}

Reason | HTTP status | Description
--- | --- | ---
`INVALID_ARGUMENT` | `400` | Malformed request body
`ALREADY_EXISTS` | `409` | `onlyName` already exists
`VALIDATION_FAILED` | `422` | `title` missing or a field value is invalid

## Update group {#update-group}

Only submit the fields you want to change. The group locating information goes in the request body; exactly one of `id` and `onlyName` must be provided, and `onlyName` is used only for locating and cannot be modified.

```http
POST /openapi/v2/itemCardGroups:update
Content-Type: application/json
```

### Request body {#update-group-body}

Parameter | Example | Required | Description
--- | --- | --- | ---
`id` | `45` | No | Group ID, mutually exclusive with `onlyName`
`onlyName` | `group1` | No | Unique group identifier, mutually exclusive with `id`; used only for locating
`title` | `Group 1` | No | Group title
`description` | - | No | Group description
`sort` | `0` | No | Sort value
`publicVisitHide` | `false` | No | Whether to hide in public visit mode
`hidden` | `false` | No | Whether to hide the group; when `true`, the navigation page does not show it
`style` | - | No | Group style, see [Group style style](#group-style) for the structure

::: details Request example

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

### Success response {#update-group-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

The response body fields match [Query group](#query-group).

### Error response {#update-group-errors}

Reason | HTTP status | Description
--- | --- | ---
`INVALID_ARGUMENT` | `400` | Malformed request body, or both `id` and `onlyName` provided
`UNAUTHENTICATED` | `401` | Authorization header missing or malformed, or the token is invalid/refresh-revoked
`NOT_FOUND` | `404` | Group does not exist or does not belong to the current account
`VALIDATION_FAILED` | `422` | Neither `id` nor `onlyName` provided, or a field value is invalid
