# Endpoint index {#api-index}

All OpenAPI V2 endpoints are listed below. See the [global reference](./index.md) for common request conventions and the [error response specification](./error_code.md) for error responses.

## Icon card endpoints {#card-apis}

Method | Endpoint | Path | Reference
--- | --- | --- | ---
`GET` | Query card | `/openapi/v2/itemCards?id={id}` or `?onlyName={onlyName}` | [Details](./apis_item_card.md#query-card)
`POST` | Create card | `/openapi/v2/itemCards` | [Details](./apis_item_card.md#create-card)
`POST` | Update card | `/openapi/v2/itemCards:update` | [Details](./apis_item_card.md#update-card)
`POST` | Batch update cards | `/openapi/v2/itemCards:batchUpdate` | [Details](./apis_item_card.md#batch-update-cards)
`POST` | Resolve site info | `/openapi/v2/siteInfo:resolve` | [Details](./apis_item_card.md#resolve-site-info)

## Icon card group endpoints {#group-apis}

Method | Endpoint | Path | Reference
--- | --- | --- | ---
`GET` | Query group | `/openapi/v2/itemCardGroups?id={id}` or `?onlyName={onlyName}`; returns a list when neither is passed | [Details](./apis_item_card_group.md#query-group)
`GET` | Query cards in group | `/openapi/v2/itemCardGroups/itemCards?id={id}` | [Details](./apis_item_card_group.md#query-group-cards)
`POST` | Create group | `/openapi/v2/itemCardGroups` | [Details](./apis_item_card_group.md#create-group)
`POST` | Update group | `/openapi/v2/itemCardGroups:update` | [Details](./apis_item_card_group.md#update-group)

> Query endpoints locate a resource by the `id` or `onlyName` query parameter; update endpoints locate it in the request body using `id` or `onlyName`. Provide exactly one of the two; providing both returns `400 INVALID_ARGUMENT`. All queries and modifications are limited to the account associated with the token; a resource belonging to another account returns `404 NOT_FOUND`.

> When instance PRO licensing is not active, querying cards in a group is rate-limited per account to 10 calls per 30 minutes.

## Search engine endpoints {#search-engine-apis}

Method | Endpoint | Path | Reference
--- | --- | --- | ---
`POST` | Add search engine | `/openapi/v2/searchEngines` | [Details](./apis_search_engine.md#add-search-engine)

> New entries are written to the account's search-box module configuration. The built-in Google/Bing are always retained. A non-PRO instance supports at most 4 search engines.

## Gallery endpoints {#gallery-apis}

Method | Endpoint | Path | Reference
--- | --- | --- | ---
`GET` | Query gallery files | `/openapi/v2/gallery?scope=private&keyword={keyword}` (`scope=public` queries the public gallery) | [Details](./apis_gallery.md#query-gallery-files)
`POST` | Upload gallery file | `/openapi/v2/gallery/uploads` | [Details](./apis_gallery.md#upload-gallery-file)
`POST` | Upload public gallery file | `/openapi/v2/publicGallery/uploads` | [Details](./apis_gallery.md#upload-public-gallery-file)

> Querying public gallery files requires only a valid token; public gallery uploads require an instance PRO license, and the account associated with the token must have the admin role.

## Backup {#backup-apis}

Method | Endpoint | Path | Reference
--- | --- | --- | ---
`POST` | Export backup | `/openapi/v2/backup:export` | [Details](./other.md#export-backup)

> Exporting a backup requires an instance PRO license, and the account associated with the token must have the admin role.

## Other {#other-apis}

Method | Endpoint | Path | Reference
--- | --- | --- | ---
`GET` | Get current user | `/openapi/v2/me` | [Details](./other.md#get-current-user)
`GET` | Get version | `/openapi/v2/version` | [Details](./other.md#get-version)
`GET` | Query Pro license | `/openapi/v2/proAuth` | [Details](./other.md#get-pro-auth)
