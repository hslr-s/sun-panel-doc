---
outline: [1,2]
---

# Icon cards {#item-cards}

The endpoints in this chapter let you query, create, and update icon cards, as well as resolve the icon and title information of an address. All write operations use `POST`.

## Common fields {#common-fields}

The following fields are shared by `POST /itemCards` and `POST /itemCards:update`, and are returned in both OpenAPI queries and responses.

### Card size cardSize {#card-size}

Value | Meaning
--- | ---
`1x1` | 1x1 (default)
`1x2` | 1x2
`2x2` | 2x2

::: info
This endpoint operates on regular cards, which support only the three sizes above. Other sizes supported by container cards and micro-app cards do not apply to this endpoint.
:::

### Open method openMethod {#open-method}

Value | Meaning
--- | ---
`currentTab` | Open in the current tab (default)
`newTab` | Open in a new tab
`modal` | Open in a floating modal

### Icon information icon {#icon}

Property | Example | Type | Description
--- | --- | --- | ---
`type` | `imageUrl` | String | Icon type: `text` for text, `imageUrl` for an image URL, `onlineIcon` for an online icon name
`src` | `https://xxx.cc/favicon.ico` | String | For `type=imageUrl`, the image URL; may be empty for `type=text` and `type=onlineIcon`
`text` | `-` | String | Text displayed when `type=text`; for `type=onlineIcon`, the online icon name (e.g. `mdi:home`)
`svgShrink` | `false` | Boolean | Whether to shrink the SVG icon. `true` renders at `0.7` scale, `false` keeps the original size; default `false`

> Compatibility: you can still pass `iconUrl` (a string), which is equivalent to `icon: { "type": "imageUrl", "src": iconUrl }`. When both are provided, `icon` takes precedence.

> For `type=onlineIcon`, put the online icon name in `text` and leave `src` empty; icon names follow Iconify naming, e.g.:

```json
{
  "type": "onlineIcon",
  "src": "",
  "text": "mdi:home"
}
```

Full icon example:

```json
{
  "type": "imageUrl",
  "src": "https://xxx.cc/favicon.ico",
  "text": "",
  "svgShrink": false
}
```

### Custom URLs customUrls {#custom-urls}

Element structure:

Field | Example | Type | Description
--- | --- | --- | ---
`name` | `备用地址` | String | URL name
`url` | `https://xxx.cc/app` | String | URL

```json
[
  {
    "name": "备用地址",
    "url": "https://xxx.cc/app"
  }
]
```

### Other fields {#other-card-fields}

Parameter | Example | Type | Description
--- | --- | --- | ---
`showTitle` | `true` | Boolean | Whether to show the title, default `true`
`showDescription` | `false` | Boolean | Whether to show the description, default `false`
`background` | `""` | String | Card background color, accepts CSS color values; an empty string uses the default background
`textColor` | `""` | String | Text color; an empty string means the color is chosen automatically
`customUrls` | `[]` | Array | List of custom URLs, see [Custom URLs customUrls](#custom-urls) for the element structure
`remarks` | `""` | String | Remarks, returned in OpenAPI responses
`sort` | `0` | Int | Card sort order; lower values appear first. If omitted on create, the card is placed at the end; if omitted on update, the existing value is preserved

> Value constraints:
> - Boolean fields (`showTitle`, `showDescription`, `icon.svgShrink`) must be JSON booleans `true` / `false`; `0` / `1` or strings are not accepted.
> - `cardSize`, `openMethod`, and `icon.type` use the string enums listed above; when `icon.type` is omitted it is treated as `imageUrl`.
> - `title` is at most 50 characters, `description` at most 1000 characters, and `onlyName` at most 200 characters.
>
> A value or length that violates the constraints returns `422 VALIDATION_FAILED`; a non-boolean value in a boolean field returns `400 INVALID_ARGUMENT` as a malformed request body.

## Query card {#query-card}
::: warning Non-PRO licensing limit
At most 100 calls to this API per 30 minutes.
:::

```http
GET /openapi/v2/itemCards?id=123
GET /openapi/v2/itemCards?onlyName=test_baidu
```

### Query parameters {#query-card-params}

Parameter | Example | Required | Description
--- | --- | --- | ---
`id` | `123` | No | Card ID, mutually exclusive with `onlyName`
`onlyName` | `test_baidu` | No | Unique card identifier, mutually exclusive with `id`

::: warning Locating rule
Exactly one of `id` or `onlyName` must be provided: providing both or neither returns `400 INVALID_ARGUMENT`.
:::

### Success response {#query-card-response}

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

The response fields match the request body of [Create card](#create-card), plus the following read-only fields:

Parameter | Example | Type | Description
--- | --- | --- | ---
`id` | `123` | Int | Card ID
`onlyName` | `test_baidu` | String | Unique card identifier
`iconUrl` | `/uploads/2026/12/5/favicon.ico` | String | Icon URL, same as `icon.src`
`itemCardGroupOnlyName` | `neizhi-app` | String | Unique identifier of the group the card belongs to

### Error response {#query-card-errors}

Reason | HTTP status | Description
--- | --- | ---
`INVALID_ARGUMENT` | `400` | `id` / `onlyName` missing or both provided, or `id` is not a positive integer
`UNAUTHENTICATED` | `401` | Authorization header missing or malformed, or the token is invalid/refresh-revoked
`NOT_FOUND` | `404` | Card does not exist or does not belong to the current account

## Query all cards in a group {#query-group-cards-redirect}

To query all regular cards under a group, use the group endpoint:

```http
GET /openapi/v2/itemCardGroups/itemCards?id={id}
```

See [Icon card groups · Query cards in group](./apis_item_card_group.md#query-group-cards) for parameters, a response example, and rate-limit details.

## Create card {#create-card}

::: warning Non-PRO licensing limit
At most 50 calls to this API per 30 minutes.
:::

```http
POST /openapi/v2/itemCards
Content-Type: application/json
```

### Request body {#create-card-body}

Parameter | Example | Required | Description
--- | --- | --- | ---
`onlyName` | `test_baidu` | No | Unique identifier; left empty when omitted, later located via `id`
`iconUrl` | `https://xxx.cc/favicon.ico` | No | Icon URL, compatibility form
`icon` | - | No | Icon information, see [Icon information](#icon)
`title` | `Baidu` | No | Title
`url` | `https://www.baidu.com` | Yes | URL
`lanUrl` | - | No | Intranet URL
`description` | - | No | Description
`cardSize` | `2x2` | No | Card size, default `1x1`
`showTitle` | `true` | No | Whether to show the title
`showDescription` | `false` | No | Whether to show the description, default `false`
`background` | `#2a2a2a6b` | No | Card background color
`openMethod` | `currentTab` | No | Open method, default `currentTab`
`textColor` | `#FFFFFF` | No | Text color
`customUrls` | - | No | List of custom URLs
`remarks` | - | No | Remarks
`itemCardGroupId` | `100` | No | Group ID
`sort` | `0` | No | Sort order; lower values appear first. If omitted, the card is placed at the end

::: details Request example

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

### Success response {#create-card-response}

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /openapi/v2/itemCards?onlyName=test_baidu
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

When `onlyName` is not passed, `Location` is `/openapi/v2/itemCards?id=123`.

The response body fields match [Query card](#query-card).

### Error response {#create-card-errors}

Reason | HTTP status | Description
--- | --- | ---
`INVALID_ARGUMENT` | `400` | Malformed request body
`NOT_FOUND` | `404` | The specified group does not exist
`ALREADY_EXISTS` | `409` | `onlyName` already exists
`VALIDATION_FAILED` | `422` | A required field is missing or a field value is invalid

## Update card {#update-card}

::: warning Non-PRO licensing limit
At most 50 calls to this API per 30 minutes.
:::

Only submit the fields you want to change. The card locating information goes in the request body; exactly one of `id` and `onlyName` must be provided, and `onlyName` is used only for locating and cannot be modified.

```http
POST /openapi/v2/itemCards:update
Content-Type: application/json
```

### Request body {#update-card-body}

Parameter | Example | Required | Description
--- | --- | --- | ---
`id` | `123` | No | Card ID, mutually exclusive with `onlyName`
`onlyName` | `test_baidu` | No | Unique card identifier, mutually exclusive with `id`; used only for locating
Other fields | - | No | Same as the [Create card](#create-card) request body, excluding `id` and `onlyName`

::: details Request example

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

### Success response {#update-card-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

The response body fields match [Query card](#query-card).

### Error response {#update-card-errors}

Reason | HTTP status | Description
--- | --- | ---
`INVALID_ARGUMENT` | `400` | Malformed request body, or both `id` and `onlyName` provided
`UNAUTHENTICATED` | `401` | Authorization header missing or malformed, or the token is invalid/refresh-revoked
`NOT_FOUND` | `404` | The card or the specified group does not exist
`VALIDATION_FAILED` | `422` | Neither `id` nor `onlyName` provided, or a field value is invalid

## Batch update cards {#batch-update-cards}

::: warning Non-PRO licensing limit
At most 20 calls to this API per 30 minutes.
:::

There is no limit on the number of `items` per call. Multiple update requests are combined into one call, and a failure on one card does not interrupt updates to the others.

```http
POST /openapi/v2/itemCards:batchUpdate
Content-Type: application/json
```

### Request body {#batch-update-body}

Parameter | Example | Required | Description
--- | --- | --- | ---
`items` | - | Yes | Array of cards, containing at least 1 item
`items[].id` | `123` | No | ID of the card to update, mutually exclusive with `items[].onlyName`
`items[].onlyName` | `test_baidu` | No | Unique identifier of the card to update, mutually exclusive with `items[].id`
Other `items[]` fields | - | No | Same request-body fields as [Update card](#update-card)

::: warning Locating rule
Each item must provide exactly one of `id` or `onlyName`: providing both makes that item return `INVALID_ARGUMENT`, and providing neither returns `VALIDATION_FAILED`. A locating failure on one item does not affect the others.
:::

::: details Request example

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

### Success response {#batch-update-response}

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

`failItems` fields:

Parameter | Description
--- | ---
`id` | Card ID of the failed item; returned when located by `id`
`onlyName` | Unique identifier of the failed item; returned when located by `onlyName`
`reason` | Failure reason, using the same values as other error responses: `INVALID_ARGUMENT`, `NOT_FOUND`, `ALREADY_EXISTS`, `VALIDATION_FAILED`, `INTERNAL_ERROR`
`detail` | Failure details

> As long as the overall request can be parsed and executed, the top-level status code is `200`. Per-item failures are returned via `failItems`, with `reason` using the same stable identifiers as error responses.

### Error response {#batch-update-errors}

Reason | HTTP status | Description
--- | --- | ---
`INVALID_ARGUMENT` | `400` | Malformed request body
`VALIDATION_FAILED` | `422` | `items` is empty, or an item provides neither `id` nor `onlyName`

## Resolve site info {#resolve-site-info}

Request the target address and resolve metadata such as its favicon and title, returning only the resolution result.

::: warning Non-PRO licensing limit
At most 20 calls to this API per 30 minutes.
:::

```http
POST /openapi/v2/siteInfo:resolve
Content-Type: application/json
```

### Request body {#resolve-site-info-body}

Parameter | Example | Required | Description
--- | --- | --- | ---
`url` | `https://xxx.cc` | Yes | Target site address, must include `http://` or `https://`

::: details Request example

```json
{
  "url": "https://xxx.cc"
}
```

:::

### Success response {#resolve-site-info-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

The icon URL may resolve to several candidates: `faviconList` returns the full array, and `iconUrl` is just the first, recommended one.

Parameter | Example | Description
--- | --- | ---
`title` | `xxx - Home` | Site title, from `og:title` first, then `<title>`
`description` | `example site` | Site description
`host` | `xxx.cc` | Site domain
`iconUrl` | `https://xxx.cc/favicon.ico` | String, recommended icon URL, taken from the first item of `faviconList`
`faviconList` | - | Array&lt;String&gt;, all resolved candidate icon URLs; falls back to `protocol://domain/favicon.ico` when there are none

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

### Error response {#resolve-site-info-errors}

Reason | HTTP status | Description
--- | --- | ---
`INVALID_SITE_URL` | `400` | Malformed URL
`VALIDATION_FAILED` | `422` | `url` missing
`SITE_INFO_FETCH_FAILED` | `502` | The target site is unreachable or resolution failed
