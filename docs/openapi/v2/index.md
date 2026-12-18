---
outline: [2,3]
---

# Open API `V2` Specification <Badge type="tip" text="new" /> {#overview}

> [!tip] Must-read
> Supported starting from `v2.0.3`.
>
> OpenAPI V2 is a new, independent generation of the API.
> It mainly covers capabilities available under a standalone account, except for endpoints explicitly marked as requiring the `admin` role. Card, group, and private gallery endpoints are scoped to the account associated with the current token; public gallery files are visible to all accounts, while public gallery uploads and backups are instance-level endpoints that additionally require PRO and the admin role.
>
> **Some endpoints are subject to time/call limits when PRO is not licensed. See each endpoint's reference for its specific limit.**

> [!IMPORTANT]
> V2 uses only `GET` and `POST`: use `GET` for reads, and `POST` for creating, updating, bulk operations, and uploads.

## Basics {#basics}

Item | Description
--- | ---
Base path | `http://your-domain/openapi/v2`
Request format | `GET` parameters go in the query string; `POST` defaults to `application/json`, and file uploads use `multipart/form-data` (field `file`)

## Authentication {#authentication}

View and refresh the token in Sun-Panel under `Settings` → `OpenAPI`. V2 accepts only the Bearer header and no longer accepts V1's `token` header.

```http
Authorization: Bearer <token>
```

```http
GET /openapi/v2/itemCards?onlyName=test_baidu HTTP/1.1
Host: your-domain
Authorization: Bearer ieyqw0x9nngzukrrmivx84hj7l2xkr1t
Accept: application/json
```

## Request headers {#request-headers}

Header | Required | Example | Description
--- | --- | --- | ---
`Content-Type` | Recommended for `POST` JSON requests | `application/json; charset=utf-8` | Except file upload endpoints
`Accept` | No | `application/json` | Recommended
`Request-Id` | No | `01J8Z9K2M3N4P5Q6R7S8T9V0W1` | Custom trace ID; the server strips newlines and limits the length to 128 characters

> For the authentication header, see [Authentication](#authentication) above.

## Response headers {#response-headers}

Header | Description
--- | ---
`Request-Id` | Trace ID for this request, returned with every response
`Location` | Access path of the new resource, returned on `201 Created`
`Retry-After` | Suggested retry wait time in seconds, returned on `429` rate limiting

## Response conventions {#response-conventions}

A successful response returns the resource JSON directly, without `code`, `msg`, or `data`.

::: details Example of a successful query response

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

::: details Example of a successful create response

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

Success status codes:

- `200 OK`: queries, updates, actions.
- `201 Created`: creation and uploads, also returns `Location`.

An error response has `Content-Type` `application/problem+json`; see the [Error response specification](./error_code.md) for fields and error types.

::: details Example of an error response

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

## Endpoint list {#endpoint-list}

Category | Method | Endpoint | Path
--- | --- | --- | ---
Card | `GET` | Query card | `/openapi/v2/itemCards?id={id}` or `?onlyName={onlyName}`
Card | `POST` | Create card | `/openapi/v2/itemCards`
Card | `POST` | Update card | `/openapi/v2/itemCards:update`
Card | `POST` | Batch update cards | `/openapi/v2/itemCards:batchUpdate`
Card | `POST` | Resolve site info | `/openapi/v2/siteInfo:resolve`
Group | `GET` | Query group | `/openapi/v2/itemCardGroups?id={id}` or `?onlyName={onlyName}`; returns a list when neither is passed
Group | `GET` | Query cards in group | `/openapi/v2/itemCardGroups/itemCards?id={id}`
Group | `POST` | Create group | `/openapi/v2/itemCardGroups`
Group | `POST` | Update group | `/openapi/v2/itemCardGroups:update`
Search engine | `POST` | Add search engine | `/openapi/v2/searchEngines`
Gallery | `GET` | Query gallery files | `/openapi/v2/gallery?scope=private&keyword={keyword}` (`scope=public` queries the public gallery)
Gallery | `POST` | Upload gallery file | `/openapi/v2/gallery/uploads`
Gallery | `POST` | Upload public gallery file | `/openapi/v2/publicGallery/uploads`
Backup | `POST` | Export backup | `/openapi/v2/backup:export`
Other | `GET` | Get current user | `/openapi/v2/me`
Other | `GET` | Get version | `/openapi/v2/version`
Other | `GET` | Query Pro license | `/openapi/v2/proAuth`

> Card and group query endpoints locate a resource by `id` or `onlyName`; update endpoints locate it in the request body using `id` or `onlyName`. Provide exactly one of the two; providing both returns `400 INVALID_ARGUMENT`. Card, group, and private gallery queries and modifications are limited to the account associated with the token; a resource belonging to another account returns `404 NOT_FOUND`. Gallery queries select the scope with `scope=private|public`.

> Querying public gallery files requires only a valid token; public gallery uploads and backup exports require an instance PRO license, and the account associated with the token must have the admin role.

## Relationship with V1 {#v1-relation}

V2 is an independent API: its paths, authentication header, response structure, and error model all differ from V1. V1 remains available at `/openapi/v1`; V2 clients need to adapt according to this document.
