---
outline: [1,2]
---

# Gallery {#gallery}

Gallery endpoints support fuzzy lookup by filename keyword and uploading images or videos. `scope` distinguishes the current account's private gallery from the instance's public gallery; a successful upload returns a `fileUrl` that can be used directly as a card icon, wallpaper, or video card.

## Query gallery files {#query-gallery-files}

Fuzzy lookup by filename keyword. `scope=private` queries the private gallery of the account associated with the current token; `scope=public` queries the instance's public gallery. `%` and `_` in the keyword are treated as ordinary characters.

```http
GET /openapi/v2/gallery?scope=private&keyword=wallpaper&type=wallpaper&page=1&pageSize=20
Authorization: Bearer <token>
```

### Query parameters {#query-gallery-files-params}

Parameter | Example | Required | Description
--- | --- | --- | ---
`scope` | `private` | Yes | `private` for the current account's private gallery; `public` for the instance's public gallery
`keyword` | `wallpaper` | Yes | Filename fuzzy keyword, `1`–`100` characters; `%` and `_` are treated as ordinary characters, matching is ASCII case-insensitive
`type` | `wallpaper` | No | File category: `all` for all, `wallpaper` for wallpapers, `cardIcon` for icons; default `all`
`page` | `1` | No | Page number in the range `1`–`1000000`; default `1`
`pageSize` | `20` | No | Number of items per page in the range `1`–`100`; default `20`

::: details curl example

```bash
curl -G 'https://your-domain/openapi/v2/gallery' \
  -H 'Authorization: Bearer ieyqw0x9nngzukrrmivx84hj7l2xkr1t' \
  --data-urlencode 'scope=private' \
  --data-urlencode 'keyword=wallpaper' \
  --data-urlencode 'type=wallpaper' \
  --data-urlencode 'page=1' \
  --data-urlencode 'pageSize=20'
```

:::

### Success response {#query-gallery-files-response}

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

Results are sorted by creation time descending, with ties broken by `id` descending. `fileUrl` is a relative path and can be used directly as a card icon, wallpaper, or video URL.

### Error response {#query-gallery-files-errors}

Reason | HTTP status | Description
--- | --- | ---
`INVALID_ARGUMENT` | `400` | `scope`, `keyword`, `type`, `page`, or `pageSize` is invalid
`UNAUTHENTICATED` | `401` | Authorization header missing or malformed, or the token is invalid/refresh-revoked
`INTERNAL_ERROR` | `500` | Server failed to query the gallery

## Upload common notes {#upload-common}

Form field | Example | Required | Description
--- | --- | --- | ---
`file` | - | Yes | The file to upload
`type` | `cardIcon` | No | File category: `unknown` unknown, `wallpaper` wallpaper, `cardIcon` icon. Treated as `unknown` when omitted; other values return `422 VALIDATION_FAILED`

Supported extensions: `.png`, `.jpg`, `.gif`, `.jpeg`, `.webp`, `.svg`, `.ico`, `.avif`, `.heic`, `.mp4`, `.webm`, `.ogg`.

> `fileUrl` is a relative path and can be used directly as a card's `icon.src`, `url`, or video URL.

## Upload gallery file {#upload-gallery-file}
::: warning Non-PRO licensing limit
At most 10 calls to this API per 30 minutes.
:::
The uploaded file goes into the **current account's private gallery** and is not visible to other accounts.

```http
POST /openapi/v2/gallery/uploads
Content-Type: multipart/form-data
Authorization: Bearer <token>
```

::: details curl example

```bash
curl -X POST 'https://your-domain/openapi/v2/gallery/uploads' \
  -H 'Authorization: Bearer ieyqw0x9nngzukrrmivx84hj7l2xkr1t' \
  -F 'type=cardIcon' \
  -F 'file=@/path/to/icon.png'
```

:::

### Success response {#upload-gallery-file-response}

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

### Error response {#upload-gallery-file-errors}

Reason | HTTP status | Description
--- | --- | ---
`UNAUTHENTICATED` | `401` | Authorization header missing or malformed, or the token is invalid/refresh-revoked
`UNSUPPORTED_FILE_FORMAT` | `422` | The file extension is not supported
`VALIDATION_FAILED` | `422` | `file` missing, or `type` is not one of `unknown`, `wallpaper`, `cardIcon`
`GALLERY_UPLOAD_RATE_LIMIT_NON_PRO` | `429` | When instance PRO licensing is not active, more than 10 uploads per account per 30 minutes
`UPLOAD_FAILED` | `500` | Server failed to save the file

::: details Rate-limit error response example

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

## Upload public gallery file <Badge type="danger" text="Admin role" /> <Badge type="warning" text="PRO" /> {#upload-public-gallery-file}

The uploaded file goes into the **public gallery**, where it is visible to and usable by all accounts. This endpoint requires an active instance PRO license, and the account associated with the token must have the admin role.

```http
POST /openapi/v2/publicGallery/uploads
Content-Type: multipart/form-data
Authorization: Bearer <token>
```

::: details curl example

```bash
curl -X POST 'https://your-domain/openapi/v2/publicGallery/uploads' \
  -H 'Authorization: Bearer ieyqw0x9nngzukrrmivx84hj7l2xkr1t' \
  -F 'type=cardIcon' \
  -F 'file=@/path/to/icon.svg'
```

:::

### Success response {#upload-public-gallery-file-response}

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

### Error response {#upload-public-gallery-file-errors}

Reason | HTTP status | Description
--- | --- | ---
`UNAUTHENTICATED` | `401` | Authorization header missing or malformed, or the token is invalid/refresh-revoked
`PERMISSION_DENIED` | `403` | The account associated with the token is not an administrator
`PRO_LICENSE_REQUIRED` | `403` | Instance PRO license is not active or has expired
`UNSUPPORTED_FILE_FORMAT` | `422` | The file extension is not supported
`VALIDATION_FAILED` | `422` | `file` missing, or `type` is not one of `unknown`, `wallpaper`, `cardIcon`
`UPLOAD_FAILED` | `500` | Server failed to save the file
