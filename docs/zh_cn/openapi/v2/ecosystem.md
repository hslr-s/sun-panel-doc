---
outline: [2,3]
---

# OpenAPI 生态应用 {#ecosystem}

Sun-Panel 的浏览器扩展、微信小程序和 MCP 服务都基于 OpenAPI 构建。使用前请先在 `设置 → OpenAPI` 启用接口并获取 V2 token，鉴权方式和接口地址见 [OpenAPI V2 文档](/zh_cn/openapi/v2/)。

> [!IMPORTANT]
> 非 PRO 用户的部分接口有调用频率限制。高频调用建议升级 PRO，具体限制以各接口文档为准。

## 浏览器扩展 {#browser-extension}

[Sun-Panel BE](https://github.com/hslr-s/sun-panel-browser-extension) 可以把自托管的 Sun-Panel 设置为浏览器新标签页，并将当前访问的页面快速添加到面板卡片中。

- [安装与使用说明](/zh_cn/browser_extension/index)
- [更新日志](/zh_cn/browser_extension/update_log)


## MCP 服务 {#mcp}

通过 MCP 让 AI 助手直接管理卡片和分组，例如「列一下我的分组」「新建一个分组并添加常用网站」。该服务基于 OpenAPI V2 开发，需要 V2 token（V1 不适用）。

- [用 AI 管理 Sun-Panel（MCP）](/zh_cn/usage/mcp)
- [OpenAPI V2 接口索引](/zh_cn/openapi/v2/apis)


## 微信小程序 {#mini-program}

基于 OpenAPI 实现的微信小程序入口，用于在手机上访问和管理面板内容。

搜索 `红烧猎人Sun-Panel` 或者 扫码打开小程序：

<img src="/images/openapi/wechat_mini_program_qr.jpg" alt="Sun-Panel 微信小程序码" width="240" />


