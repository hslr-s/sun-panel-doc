# 用 AI 管理 Sun-Panel（MCP）

> [!TIP] Sun-Panel v2.0.3 开始支持
> **说句话，AI 就帮你把卡片、分组建好。** 比如 **"给我新建一个分组并添加一些常用的互联网网站"**，**"列一下我的分组"**——不用再打开网页一个个点。配置一次，永久可用。本 MCP 基于 [OpenAPI v2](/zh_cn/openapi/v2/) 能力开发。

## 先准备两样东西

1. **面板地址**：如 `https://panel.example.com`
2. **token**：Sun-Panel `设置` → `OpenAPI` 里获取（OpenAPI V1 地址 不适用）

## 配置

<!-- ### 方法一：让 AI 自己配（最简单） -->

把地址和 token 换成你自己的，直接发给 AI：

```
帮我配置 Sun-Panel MCP：面板地址 https://panel.example.com，
OpenAPI V2 token 是 xxx，用 npx -y @sun-panel/sun-panel-mcp 这个包。
配置好之后重启并测试连接。
```

适合能改自己配置的 AI 工具（如 WorkBuddy）。你什么都不用手动写。

<!-- ### 方法二：手动写配置

把下面这段加进 AI 工具 MCP 配置文件（`~/.workbuddy/mcp.json`，Claude Desktop / Cursor 同理）的 `mcpServers` 里，**别覆盖已有服务**：

```json
{
  "mcpServers": {
    "sunpanel": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@sun-panel/sun-panel-mcp"],
      "env": {
        "SUNPANEL_BASE_URL": "https://panel.example.com",
        "SUNPANEL_OPENAPI_TOKEN": "换成你的 V2 token"
      }
    }
  }
}
```

只改地址和 token 两处，**保存后重启 AI 工具**。服务会自动下载，首次稍等几秒。 -->

## 这样跟 AI 说

直接复制：

```
用 sunpanel MCP 测一下连接，然后列出我所有的分组。
```

通了之后，想干什么就直说：

```
加一张卡片：标题「GitHub」，网址 https://github.com，图标你自己找。
```

再多举几个例子：

```
给我建一个国内常用网站的卡片分组。
```

```
给我新建一个百度的搜索引擎。
```

```
隐藏掉 xxx 分组下所有卡片的标题。
```

```
把 xxx 分组下所有的卡片尺寸改为 1×1。
```

```
从 GitHub 下载仓库（https://github.com/xushier/HD-Icons）的所有图标，并且给我上传到公共图库。
```

更多玩法自行探索吧！

## 遇到提示怎么办

- **429 要等待**：调用太频繁，AI 会告诉你等多久；想提额去 [PRO](https://pro.sun-panel.top)。
- **要 PRO**：公共图库上传、备份导出需 PRO + 管理员，配置里加 `"SUNPANEL_ENABLE_ADMIN_TOOLS": "true"` 开启。
- **没这功能**：AI 会自动查有没有新版并告诉你，不会瞎编。

> [!WARNING]
> 暂无删除卡片/分组的工具，建错需在网页手动删——重要操作前可以让 AI 先列出来给你确认。
