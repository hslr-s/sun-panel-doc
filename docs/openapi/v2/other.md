---
outline: [1,2]
---

# Other endpoints {#other}

## Get current user {#get-current-user}

Query the basic information of the account associated with the current OpenAPI token. This endpoint needs no request parameters and can be used to confirm which account and role the token belongs to.

```http
GET /openapi/v2/me
Authorization: Bearer <token>
```

### Success response {#get-current-user-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

Field | Example | Description
--- | --- | ---
`id` | `1` | Current account ID
`role` | `admin` | Role enum: `admin` administrator, `user` regular user, `unknown` unknown role (returned when an internal value is not recognized)

```json
{
  "id": 1,
  "role": "admin"
}
```

The response does not contain `username`, `password`, `token`, `mail`, `referralCode`, `headImage`, `name`, or `nickname`.

### Error response {#get-current-user-errors}

Reason | HTTP status | Description
--- | --- | ---
`UNAUTHENTICATED` | `401` | Authorization header missing or malformed, or the token is invalid/refresh-revoked

## Get version {#get-version}

Generally used for connection testing. This endpoint needs no request parameters.

```http
GET /openapi/v2/version
```

### Success response {#get-version-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

Field | Example | Description
--- | --- | ---
`version` | `v2.0.3` | Version string
`versionCode` | `105` | Version number

```json
{
  "version": "v2.0.3",
  "versionCode": 105
}
```

### Error response {#get-version-errors}

Reason | HTTP status | Description
--- | --- | ---
`UNAUTHENTICATED` | `401` | Authorization header missing or malformed, or the token is invalid/refresh-revoked

## Query Pro license {#get-pro-auth}

Query whether the current instance has a valid Pro license. This endpoint needs no request parameters, and the response does not include an expiration time.

```http
GET /openapi/v2/proAuth
```

### Success response {#get-pro-auth-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

The response body is a JSON object whose only field `hasPro` is a Boolean: `true` means the Pro license is valid, `false` means it is not licensed or has expired.

Field | Example | Description
--- | --- | ---
`hasPro` | `true` | Boolean, whether the instance has a valid Pro license

```json
{
  "hasPro": true
}
```

### Error response {#get-pro-auth-errors}

Reason | HTTP status | Description
--- | --- | ---
`UNAUTHENTICATED` | `401` | Authorization header missing or malformed, or the token is invalid/refresh-revoked

## Export backup <Badge type="danger" text="Admin role" /> <Badge type="warning" text="PRO" /> {#export-backup}

Export a complete backup package. The account associated with the token must have the `admin` role.

```http
POST /openapi/v2/backup:export
```

The request has no parameters.

### Success response {#export-backup-response}

```http
HTTP/1.1 200 OK
Content-Type: application/zip
Content-Disposition: attachment; filename="Sun-Panel_backup_v2_xxx.zip"
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

The response body is a binary zip file, not JSON. The client should save it directly using the filename specified in `Content-Disposition`.

### Error response {#export-backup-errors}

Reason | HTTP status | Description
--- | --- | ---
`UNAUTHENTICATED` | `401` | Authorization header missing or malformed, or the token is invalid/refresh-revoked
`PERMISSION_DENIED` | `403` | The account associated with the token is not an administrator
`PRO_LICENSE_REQUIRED` | `403` | Instance PRO license is not active or has expired
`BACKUP_FAILED` | `500` | Failed to create the backup file
