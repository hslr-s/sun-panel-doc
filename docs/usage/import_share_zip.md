# Import Share Config via CLI

> [!TIP] Supported from v2.0.3
>
> You can import a Sun-Panel **share config package** directly from the command line without signing in to the web UI. Common use cases:
>
> - Integrating Sun-Panel as the default navigation page in a third-party system;
> - Importing preconfigured site cards with one command.
>
> A share config package can be obtained in either of the following ways:
>
> - Generated from **Settings → Import/Export → Export** in the web UI;
> - Generated manually according to the export package specification.
>
> The package contains `config.json` (groups and cards) and an optional `icon-images/` folder of local icons. Imported groups and cards belong to the **first administrator account**.

## Command

```sh
./sun-panel -import-share /path/to/SunPanel-Config.zip
```

| Option | Required | Description |
| --- | --- | --- |
| `-import-share <path>` | Yes | Path to the share config zip |
| `-config-path <dir>` | No | Configuration directory, defaults to `./conf` |

If you use Docker, enter the container first:

```sh
docker exec -it sun-panel bash
./sun-panel -import-share /path/to/SunPanel-Config.zip
```

::: info Result
When the import finishes, the command prints the result and exits. It does **not** start the service:

```text
>>> Importing share zip "/path/to/SunPanel-Config.zip" into administrator "admin@sun.cc"
>>> Import completed successfully
```
:::

## Account rules

- The import target is always the **first administrator account** (role = administrator, earliest created), the same account the `-password-reset` command operates on.
- The command **never creates accounts**. If no administrator account is found, it exits with an error.
- If the database has no accounts at all, a default administrator is created automatically while connecting to the database (`admin@sun.cc` / `12345678` by default, or set via the `SUN_PANEL_ADMIN_USERNAME` and `SUN_PANEL_ADMIN_PASSWORD` environment variables), and the import goes to that account.

## Import behavior

- The share package version is checked first; an incompatible major version causes an error.
- After validation, local icons are written to disk, then groups, cards and file records are written in a **single transaction**.
- Any failure rolls back the transaction and removes the icons already written, leaving no partial data.
- Icons are matched by file name against `icon-images/` and card icon URLs are rewritten accordingly; `type=1` text icons and http(s) icons are skipped.
- All groups and cards are imported as **new** data; existing configuration is not overwritten.

::: warning Note
This command only imports share config packages created by **Import/Export** in the web UI. It is **not** for full backup packages — use the **Migration & Backup** feature to restore those.
:::
