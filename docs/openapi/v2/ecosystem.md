---
outline: [2,3]
---

# OpenAPI Ecosystem {#ecosystem}

The Sun-Panel browser extension, WeChat mini program, and MCP service are all built on OpenAPI. Before using them, enable the API in `Settings → OpenAPI` and get a V2 token. Authentication and endpoint details are in the [OpenAPI V2 reference](/openapi/v2/).

> [!IMPORTANT]
> Some endpoints are rate-limited for non-PRO users. For high-volume usage, upgrading to PRO is recommended; check each API reference for the exact limits.

## Browser Extension {#browser-extension}

[Sun-Panel BE](https://github.com/hslr-s/sun-panel-browser-extension) lets you set your self-hosted Sun-Panel as the browser new tab page and quickly add the current page to a card group.

- [Installation and usage](/browser_extension/index)
- [Changelog](/browser_extension/update_log)

## MCP Service {#mcp}

Use MCP to let an AI assistant manage cards and groups directly, for example "list my groups" or "create a group and add my favorite websites". It is built on OpenAPI V2 and requires a V2 token (V1 will not work).

- [Manage Sun-Panel with AI (MCP)](/usage/mcp)
- [OpenAPI V2 endpoint index](/openapi/v2/apis)

## WeChat Mini Program {#mini-program}

A WeChat mini program entry point built on OpenAPI, for accessing and managing your panel from a phone. Search for `红烧猎人Sun-Panel` or scan the code to open it:

<img src="/images/openapi/wechat_mini_program_qr.jpg" alt="Sun-Panel WeChat mini program QR code" width="240" />
