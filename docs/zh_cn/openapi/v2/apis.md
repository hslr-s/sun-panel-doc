# 接口索引 {#api-index}

OpenAPI V2 的全部接口如下。通用请求约定见 [全局说明](./index.md)，错误响应见 [错误响应规范](./error_code.md)。

## 图标卡片相关 {#card-apis}

方法 | 接口 | 路径 | 文档
--- | --- | --- | ---
`GET` | 查询卡片 | `/openapi/v2/itemCards?id={id}` 或 `?onlyName={onlyName}` | [查看详情](./apis_item_card.md#query-card)
`POST` | 创建卡片 | `/openapi/v2/itemCards` | [查看详情](./apis_item_card.md#create-card)
`POST` | 更新卡片 | `/openapi/v2/itemCards:update` | [查看详情](./apis_item_card.md#update-card)
`POST` | 批量更新卡片 | `/openapi/v2/itemCards:batchUpdate` | [查看详情](./apis_item_card.md#batch-update-cards)
`POST` | 解析地址信息 | `/openapi/v2/siteInfo:resolve` | [查看详情](./apis_item_card.md#resolve-site-info)

## 图标卡片分组相关 {#group-apis}

方法 | 接口 | 路径 | 文档
--- | --- | --- | ---
`GET` | 查询分组 | `/openapi/v2/itemCardGroups?id={id}` 或 `?onlyName={onlyName}`；不传时返回列表 | [查看详情](./apis_item_card_group.md#query-group)
`GET` | 查询分组内卡片 | `/openapi/v2/itemCardGroups/itemCards?id={id}` | [查看详情](./apis_item_card_group.md#query-group-cards)
`POST` | 创建分组 | `/openapi/v2/itemCardGroups` | [查看详情](./apis_item_card_group.md#create-group)
`POST` | 更新分组 | `/openapi/v2/itemCardGroups:update` | [查看详情](./apis_item_card_group.md#update-group)

> 查询接口使用 `id` 或 `onlyName` 查询参数定位；更新接口在请求体中使用 `id` 或 `onlyName` 定位。两者二选一，同时提供时返回 `400 INVALID_ARGUMENT`。所有查询和修改都限定在 token 对应账号内，非本人资源返回 `404 NOT_FOUND`。

> 实例 PRO 授权未生效时，查询分组内卡片按 token 对应账号限流，每 30 分钟最多 10 次。

## 搜索引擎相关 {#search-engine-apis}

方法 | 接口 | 路径 | 文档
--- | --- | --- | ---
`POST` | 添加搜索引擎 | `/openapi/v2/searchEngines` | [查看详情](./apis_search_engine.md#add-search-engine)

> 新增项写入 token 对应账号的搜索框模块配置，内置 Google/Bing 始终保留。非 PRO 实例最多 4 个搜索引擎。

## 图库相关 {#gallery-apis}

方法 | 接口 | 路径 | 文档
--- | --- | --- | ---
`GET` | 查询图库文件 | `/openapi/v2/gallery?scope=private&keyword={keyword}`（`scope=public` 查询公共图库） | [查看详情](./apis_gallery.md#query-gallery-files)
`POST` | 上传图库文件 | `/openapi/v2/gallery/uploads` | [查看详情](./apis_gallery.md#upload-gallery-file)
`POST` | 上传公共图库文件 | `/openapi/v2/publicGallery/uploads` | [查看详情](./apis_gallery.md#upload-public-gallery-file)

> 公共图库文件查询使用有效 token 即可；公共图库上传需要实例 PRO 授权，且 token 对应账号必须是管理员角色。

## 备份 {#backup-apis}

方法 | 接口 | 路径 | 文档
--- | --- | --- | ---
`POST` | 导出备份 | `/openapi/v2/backup:export` | [查看详情](./other.md#export-backup)

> 导出备份需要实例 PRO 授权，且 token 对应账号必须是管理员角色。

## 其他 {#other-apis}

方法 | 接口 | 路径 | 文档
--- | --- | --- | ---
`GET` | 获取当前用户 | `/openapi/v2/me` | [查看详情](./other.md#get-current-user)
`GET` | 获取版本号 | `/openapi/v2/version` | [查看详情](./other.md#get-version)
`GET` | 查询 Pro 授权 | `/openapi/v2/proAuth` | [查看详情](./other.md#get-pro-auth)
