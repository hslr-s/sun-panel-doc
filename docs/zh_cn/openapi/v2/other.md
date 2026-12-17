---
outline: [1,2]
---

# 其他接口 {#other}

## 获取当前用户 {#get-current-user}

查询当前 OpenAPI token 对应账号的基本信息。该接口不需要请求参数，可用于确认 token 所属账号和角色。

```http
GET /openapi/v2/me
Authorization: Bearer <token>
```

### 成功响应 {#get-current-user-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

参数名 | 示例值 | 说明
--- | --- | ---
`id` | `1` | 当前账号 ID
`role` | `admin` | 角色枚举：`admin` 管理员、`user` 普通用户、`unknown` 未知角色（内部值无法识别时返回）

```json
{
  "id": 1,
  "role": "admin"
}
```

响应不包含 `username`、`password`、`token`、`mail`、`referralCode`、`headImage`、`name` 或 `nickname`。

### 错误响应 {#get-current-user-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`UNAUTHENTICATED` | `401` | Authorization 头缺失或格式错误，或 token 无效/已刷新

## 获取版本号 {#get-version}

一般用于连接测试。该接口不需要请求参数。

```http
GET /openapi/v2/version
```

### 成功响应 {#get-version-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

参数名 | 示例值 | 说明
--- | --- | ---
`version` | `v2.0.3` | 版本号
`versionCode` | `105` | 版本序号

```json
{
  "version": "v2.0.3",
  "versionCode": 105
}
```

### 错误响应 {#get-version-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`UNAUTHENTICATED` | `401` | Authorization 头缺失或格式错误，或 token 无效/已刷新

## 查询 Pro 授权 {#get-pro-auth}

查询当前实例是否拥有有效的 Pro 授权。该接口不需要请求参数，响应不包含到期时间。

```http
GET /openapi/v2/proAuth
```

### 成功响应 {#get-pro-auth-response}

```http
HTTP/1.1 200 OK
Content-Type: application/json
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

响应体是 JSON 对象，唯一字段 `hasPro` 为 Boolean：`true` 表示 Pro 授权有效，`false` 表示未授权或已过期。

参数名 | 示例值 | 说明
--- | --- | ---
`hasPro` | `true` | Boolean，实例是否拥有有效的 Pro 授权

```json
{
  "hasPro": true
}
```

### 错误响应 {#get-pro-auth-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`UNAUTHENTICATED` | `401` | Authorization 头缺失或格式错误，或 token 无效/已刷新

## 导出备份  <Badge type="danger" text="管理角色" /> <Badge type="warning" text="PRO" /> {#export-backup}

导出完整备份包。Token 对应账号必须是 `管理` 角色。

```http
POST /openapi/v2/backup:export
```

请求无参数。

### 成功响应 {#export-backup-response}

```http
HTTP/1.1 200 OK
Content-Type: application/zip
Content-Disposition: attachment; filename="Sun-Panel_backup_v2_xxx.zip"
Request-Id: 01J8Z9K2M3N4P5Q6R7S8T9V0W1
```

响应体是 zip 二进制文件，不是 JSON。客户端应直接保存为 `Content-Disposition` 中指定的文件名。

### 错误响应 {#export-backup-errors}

Reason | HTTP 状态码 | 说明
--- | --- | ---
`UNAUTHENTICATED` | `401` | Authorization 头缺失或格式错误，或 token 无效/已刷新
`PERMISSION_DENIED` | `403` | token 对应账号不是管理员角色
`PRO_LICENSE_REQUIRED` | `403` | 实例 PRO 授权未开通或已过期
`BACKUP_FAILED` | `500` | 创建备份文件失败
