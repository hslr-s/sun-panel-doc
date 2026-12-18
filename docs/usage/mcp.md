# Manage Sun-Panel with AI (MCP)

> [!TIP] Supported from Sun-Panel v2.0.3
> **Just say it, and AI builds the cards and groups for you.** For example, **"create a group and add some common internet sites"** or **"list my groups"** — no more clicking through the web page one by one. Configure once and it works permanently. This MCP is built on the [OpenAPI v2](/openapi/v2/) capability.

## Prepare two things first

1. **Panel address**: e.g. `https://panel.example.com`
2. **V2 token**: get it in Sun-Panel under `Settings` → `OpenAPI` (V1 will not work)

## Configure (choose one)

### Method 1: Let AI configure itself (easiest)

Replace the address and token with your own, then send this directly to the AI:

```
Help me configure Sun-Panel MCP: panel address https://panel.example.com,
the OpenAPI V2 token is xxx, use the npx -y @sun-panel/sun-panel-mcp package.
After configuring, restart and test the connection.
```

This works with AI tools that can edit their own configuration (such as WorkBuddy). You do not need to write anything manually.

<!-- ### Method 2: Write the configuration manually

Add the following block to the `mcpServers` section of your AI tool's MCP configuration file (`~/.workbuddy/mcp.json`; same for Claude Desktop / Cursor). **Do not overwrite existing services**:

```json
{
  "mcpServers": {
    "sunpanel": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@sun-panel/sun-panel-mcp"],
      "env": {
        "SUNPANEL_BASE_URL": "https://panel.example.com",
        "SUNPANEL_OPENAPI_TOKEN": "replace with your V2 token"
      }
    }
  }
}
```

Only change the address and the token, then **save and restart the AI tool**. The service downloads automatically, so wait a few seconds on first run. -->

## What to say to AI

Copy directly:

```
Use the sunpanel MCP to test the connection, then list all my groups.
```

Once it works, just say what you want:

```
Add a card: title "GitHub", URL https://github.com, find the icon yourself.
```

A few more examples:

```
Create a card group of popular Chinese websites for me.
```

```
Create a Baidu search engine for me.
```

```
Hide the titles of all cards in group xxx.
```

```
Change the size of all cards in group xxx to 1×1.
```

```
Download all icons from the GitHub repository (https://github.com/xushier/HD-Icons) and upload them to the public gallery for me.
```

Explore more on your own!

## What if you see a prompt

- **429, wait**: too many calls; the AI will tell you how long to wait. To raise the limit, go to [PRO](https://pro.sun-panel.top).
- **Requires PRO**: uploading to the public gallery and backup export require PRO plus the admin role; enable it by adding `"SUNPANEL_ENABLE_ADMIN_TOOLS": "true"` to the configuration.
- **No such feature**: the AI automatically checks whether a newer version exists and tells you, instead of making things up.

> [!WARNING]
> There is currently no tool to delete cards/groups. If you create one by mistake, you must delete it manually in the web page — before important operations, you can ask the AI to list items first for your confirmation.
