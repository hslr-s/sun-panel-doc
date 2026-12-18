# Error response specification {#error-code}

OpenAPI V2 error responses follow the RFC 9457 `Problem Details` style. `Content-Type` is always `application/problem+json`, the HTTP status code expresses the error category, and `type` / `reason` provide stable machine-readable identifiers.

> [!IMPORTANT]
> Clients should make decisions based on `status` and `type` / `reason`; `detail` is for display only.

## Problem Details fields {#problem-details-fields}

Field | Type | Required | Description
--- | --- | --- | ---
`type` | String | Yes | URI reference of the error type, the stable primary identifier. V2 uses a path-style form `/openapi/v2/problems/{REASON}`, without a domain and without the `urn:` form
`reason` | String | Yes | Short error identifier in `UPPER_SNAKE_CASE`, convenient for client-side enumeration
`title` | String | Yes | Short human-facing title, not used for program decisions
`status` | Int | Yes | HTTP status code, matching the status in the response line
`detail` | String | No | Detailed human-facing description, **must not be used as a basis for program decisions**
`instance` | String | Yes | Request path where the error occurred, e.g. `/openapi/v2/itemCards`
`violations` | Array | No | List of field-level validation errors
`retryAfter` | Int | No | Suggested retry wait in seconds; on `429` a `Retry-After` response header is also returned

### violations field {#violations-field}

Field | Type | Description
--- | --- | ---
`field` | String | Name of the field with the error, e.g. `url`, `items[0].title`
`reason` | String | Field-level error identifier, e.g. `REQUIRED`, `INVALID`
`detail` | String | Human-facing description of the field error

## Error response example {#error-response-example}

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

## Error types {#error-types}

> `type` is derived from `reason`: `/openapi/v2/problems/{REASON}`. For example, `NOT_FOUND` maps to `/openapi/v2/problems/NOT_FOUND`.

### Authentication and permissions {#auth-errors}

- `UNAUTHENTICATED` · `401`: Authorization header missing or not in Bearer format, or the token is invalid/refresh-revoked. Do not retry.
- `PERMISSION_DENIED` · `403`: The current account is not allowed to perform the operation, e.g. a non-admin uploading to the public gallery. Do not retry.
- `PRO_LICENSE_REQUIRED` · `403`: Instance PRO license is not active or has expired, e.g. public gallery uploads. Do not retry.

### Requests and resources {#request-resource-errors}

- `INVALID_ARGUMENT` · `400`: Malformed request parameters, e.g. unparseable JSON, or both `id` and `onlyName` provided. Do not retry.
- `METHOD_NOT_ALLOWED` · `405`: Returned when a colon-action endpoint such as `:update`, `:batchUpdate`, `:resolve`, or `:export` receives a non-`POST` request; the response includes `Allow: POST`. A method mismatch on other paths returns `404 NOT_FOUND`. Do not retry.
- `INVALID_SITE_URL` · `400`: The address is not a valid http/https URL. Do not retry.
- `NOT_FOUND` · `404`: The card, group, or resource does not exist, or does not belong to the current account. Do not retry.
- `ALREADY_EXISTS` · `409`: `onlyName` already exists, or the `key` duplicates an existing engine when adding a search engine. Do not retry.
- `VALIDATION_FAILED` · `422`: Field semantic validation failed, see `violations`. Do not retry.
- `UNSUPPORTED_FILE_FORMAT` · `422`: The uploaded file extension is not supported. Do not retry.

### Rate limits and server errors {#rate-limit-server-errors}

- `GALLERY_UPLOAD_RATE_LIMIT_NON_PRO` · `429`: When instance PRO licensing is not active, private gallery uploads exceed the limit of 10 per account per 30 minutes. Wait per `retryAfter` and retry.
- `ITEM_CARD_READ_RATE_LIMIT_NON_PRO` · `429`: When instance PRO licensing is not active, querying cards exceeds the limit of 100 per account per 30 minutes. Wait per `retryAfter` and retry.
- `ITEM_CARD_CREATE_RATE_LIMIT_NON_PRO` · `429`: When instance PRO licensing is not active, creating cards exceeds the limit of 50 per account per 30 minutes. Wait per `retryAfter` and retry.
- `ITEM_CARD_UPDATE_RATE_LIMIT_NON_PRO` · `429`: When instance PRO licensing is not active, updating cards exceeds the limit of 50 per account per 30 minutes. Wait per `retryAfter` and retry.
- `ITEM_CARD_BATCH_RATE_LIMIT_NON_PRO` · `429`: When instance PRO licensing is not active, batch-updating cards exceeds the limit of 20 per account per 30 minutes. Wait per `retryAfter` and retry.
- `SITE_INFO_RESOLVE_RATE_LIMIT_NON_PRO` · `429`: When instance PRO licensing is not active, resolving site info exceeds the limit of 20 per account per 30 minutes. Wait per `retryAfter` and retry.
- `ITEM_CARD_GROUP_ITEMS_RATE_LIMIT_NON_PRO` · `429`: When instance PRO licensing is not active, querying cards in a group exceeds the limit of 10 per account per 30 minutes. Wait per `retryAfter` and retry.
- `UPLOAD_FAILED` · `500`: The server failed to save the file. A limited number of retries is acceptable.
- `BACKUP_FAILED` · `500`: Failed to create the backup file. A limited number of retries is acceptable.
- `INTERNAL_ERROR` · `500`: Internal server error. A limited number of retries is acceptable.
- `SITE_INFO_FETCH_FAILED` · `502`: The target site is unreachable or resolution failed. A limited number of retries is acceptable.

> [!TIP]
> Rate limits are counted per account associated with the OpenAPI token. When instance PRO licensing is not active, each feature is counted independently; when it is active, the limits above do not apply. When a rate limit is triggered, both the `Retry-After` response header and the `retryAfter` field are returned.

## Client handling recommendations {#client-handling}

```js
function handleProblem(status, problem, requestId) {
  switch (problem.reason) {
    case 'UNAUTHENTICATED':
      // Clear the local token; prompt to sign in again or reissue the token
      break
    case 'NOT_FOUND':
      // Inform the user the resource does not exist; do not retry
      break
    case 'ALREADY_EXISTS':
      // Inform the user of a unique identifier conflict; do not retry
      break
    case 'VALIDATION_FAILED':
      // Iterate over problem.violations to locate field errors
      break
    case 'GALLERY_UPLOAD_RATE_LIMIT_NON_PRO':
      // Wait problem.retryAfter seconds and retry
      break
    default:
      // Report or prompt based on status and requestId
      break
  }
}
```

> [!WARNING]
> The wording of `title` and `detail` may change between versions; clients must not rely on their text for logic decisions. The stable basis is `type`, `reason`, `status`, and `violations[].field`.
