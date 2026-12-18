---
outline: [1,2]
---

# Search engines {#search-engine}

Search engine endpoints append custom search engines to the search-box module configuration of the account associated with the current token. The built-in Google/Bing always exist and appear at the front of the list; added entries are always custom engines.

## Add search engine {#add-search-engine}

::: warning Non-PRO licensing limit
A non-PRO instance keeps at most 4 search engines (including the built-in Google/Bing). Exceeding this returns `403 PRO_LICENSE_REQUIRED`.
:::

```http
POST /openapi/v2/searchEngines
Authorization: Bearer <token>
Content-Type: application/json
```

### Request parameters {#add-search-engine-params}

Parameter | Example | Required | Description
--- | --- | --- | ---
`iconSrc` | `/uploads/2026/12/9/duck.svg` | Yes | Icon URL, at most `2048` characters; base64 images starting with `data:` are not accepted
`title` | `DuckDuckGo` | Yes | Engine name, at most `50` characters
`url` | `https://duckduckgo.com/?q=%s` | Yes | Search URL, must be an absolute `http` or `https` URL, at most `2048` characters; supports the `%s` keyword placeholder
`key` | `duckduckgo` | No | Engine identifier, at most `100` characters; when omitted, the server generates a 15-character unique key; duplicates an existing key return `409`
`sort` | `2` | No | Sort value, must be a non-negative integer; when omitted, the current maximum `sort + 1` is used
`isDefault` | `false` | No | Only `false` is allowed; added entries are always custom engines

::: details curl example

```bash
curl -X POST 'https://your-domain/openapi/v2/searchEngines' \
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

### Success response {#add-search-engine-response}

```http
HTTP/1.1 201 Created
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

The response body is the added search engine object:

Parameter | Example | Description
--- | --- | ---
`iconSrc` | `/uploads/2026/12/9/duck.svg` | Icon URL
`title` | `DuckDuckGo` | Engine name
`url` | `https://duckduckgo.com/?q=%s` | Search URL
`key` | `duckduckgo` | Engine identifier
`isDefault` | `false` | Whether it is a built-in default engine; added entries are always `false`
`sort` | `2` | Sort value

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

The server writes the new entry to `searchEngineList` in the `module-deskModuleSearchBox` configuration and preserves the existing `currentSearchEngine` and `newWindowOpen`. The built-in Google/Bing are always kept at the front of the list.

### Error response {#add-search-engine-errors}

Reason | HTTP status | Description
--- | --- | ---
`INVALID_ARGUMENT` | `400` | Request body is not a valid JSON object
`UNAUTHENTICATED` | `401` | Authorization header missing or malformed, or the token is invalid/refresh-revoked
`PRO_LICENSE_REQUIRED` | `403` | A non-PRO instance tries to add more than 4 search engines
`ALREADY_EXISTS` | `409` | `key` duplicates an existing engine under the current account
`VALIDATION_FAILED` | `422` | Field validation failed, see `violations`
`INTERNAL_ERROR` | `500` | Failed to read or save the search engine configuration
