[[简体中文]](https://doc.sun-panel.top/zh_cn/update/update_log_beta.html) | [English]

> Before upgrading from Docker version v1.3.0 or earlier, please read the [release notes](https://github.com/hslr-s/sun-panel/discussions/98) carefully.

> If you want to view the Docker status inside the container, make sure to mount with: `-v /var/run/docker.sock:/var/run/docker.sock` (Some devices may not support this.)
> If any exception occurs after updating, please try to force refresh the page (Ctrl+Shift+R). If it cannot be solved, you can try clearing the browser cache (Ctrl+Shift+Del).

---

## v2.0.3-beta.1

### Added
- **OpenAPI V2**: Brand-new `v2` protocol with detailed card configuration parameters, groups, gallery image upload, image queries, and backup / version endpoints. [See docs](https://doc.sun-panel.top/openapi/v2/)
- **Group management**: Groups can now be hidden in public mode / all mode; the hidden flag has been migrated to a dedicated database column.
- **Sidebar TOC component**: Swipe to switch between groups in single-group mode.
- **Session persistence**: Login sessions are now stored persistently, so you no longer need to log in again after a restart.
- **CLI**: Added the `-import-share` command for importing share configurations — one-click import of card data after a third-party integration. [See docs](https://doc.sun-panel.top/usage/import_share_zip.html)

### Fixed / Improved
- **System monitor**: Fixed errors when using Redis.
- **Sidebar TOC component**: Fixed the issue where non-first groups could not save their sort order in single-group mode.
- **Import / export**: Corrected the group background field and improved filtering performance.
- **Micro-app window**: Fixed certain features not working when the window size used the system default open mode.
- **Card management**: Icon URLs are no longer allowed to store base64 image data.
- **i18n**: Updated the prompt text for the popup open option.
- **Security**: Improved the secure storage of account information with periodic cleanup — **updating is strongly recommended**.

### Others
- **MCP**: Added the OpenAPI V2 MCP [guide](https://doc.sun-panel.top/usage/mcp.html).
- **Browser extension**: Updated to v0.1.7-beta — see the [changelog](https://doc.sun-panel.top/browser_extension/update_log.html).
- **WeChat Mini Program**: You can now view the latest Sun-Panel news and batch-manage navigation panel groups. [See details](https://doc.sun-panel.top/openapi/v2/ecosystem.html#mini-program)
