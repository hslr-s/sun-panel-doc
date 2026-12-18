# 命令行导入分享配置包

> [!TIP] v2.0.3 开始支持
>
> 可通过命令行直接导入 Sun-Panel **分享配置包**，无需登录 Web 界面。常见用途：
>
> - 将 Sun-Panel 作为默认导航页集成到第三方系统；
> - 一键导入预先配置好的站点卡片。
>
> 分享配置包可通过以下方式获取：
>
> - 在 Web 界面「设置 → 导入导出 → 导出」中生成；
> - 按导出包规范自行生成。
>
> 包内包含 `config.json`（分组与卡片配置）以及可选的 `icon-images/` 本地图标。导入的分组与卡片归属到**第一个管理员账号**。

## 命令格式

```sh
./sun-panel -import-share /path/to/SunPanel-Config.zip
```

| 参数 | 必填 | 说明 |
| --- | --- | --- |
| `-import-share <路径>` | 是 | 分享配置包 zip 的路径 |
| `-config-path <目录>` | 否 | 配置文件目录，默认 `./conf` |

如果使用 Docker，先进入容器再执行：

```sh
docker exec -it sun-panel bash
./sun-panel -import-share /path/to/SunPanel-Config.zip
```

::: info 执行结果
导入完成后命令会打印结果并退出，**不会启动服务**：

```text
>>> Importing share zip "/path/to/SunPanel-Config.zip" into administrator "admin@sun.cc"
>>> Import completed successfully
```
:::

## 账号规则

- 导入目标固定为**第一个管理员账号**（角色为管理员，按创建顺序取第一个），与命令 `-password-reset` 操作的是同一个账号。
- 命令**不会创建任何账号**。如果找不到任何管理员账号，会报错退出。
- 如果数据库中一个账号都没有，程序在连接数据库时会自动创建默认管理员（默认是 `admin@sun.cc` / `12345678`，或由 `SUN_PANEL_ADMIN_USERNAME`、`SUN_PANEL_ADMIN_PASSWORD` 环境变量指定），随后导入到该账号。

## 导入行为

- 先校验分享包版本兼容性，主版本不兼容时报错退出。
- 校验通过后，把 zip 内的本地图标落盘，再在**一个事务**中写入分组、卡片和文件记录。
- 任一步失败都会回滚事务并清理已落盘的图标文件，避免留下残留数据。
- 图标按文件名匹配 zip 内的 `icon-images/`，并自动改写卡片中的图标地址；`type=1` 的文字图标与 http(s) 图标不处理。
- 所有分组和卡片都作为**新数据**导入，不覆盖已有配置。

::: warning 注意
该命令只导入 Web 界面「导入导出」生成的分享配置包，**不是**完整备份包。完整备份包请使用「迁移、备份」功能恢复。
:::
