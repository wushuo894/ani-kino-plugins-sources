# ani-kino-plugins-sources

`ani-kino` 官方与社区插件源索引仓库，提供统一的 `plugins.json` 清单供 AniKino 插件商店检索、校验客户端与服务器最低版本，并通过 GitHub Release 下载与更新 `.akpkg` 插件包。

- 默认线上索引地址：`https://ani-kino-plugins-sources.wushuo.top/plugins.json`
- 官方插件仓库：`https://github.com/wushuo894/ani-kino-plugins`

## 目录结构

```text
ani-kino-plugins-sources/
├── plugins.json                  # 插件索引清单（tags + plugins）
├── scripts/
│   └── validate.mjs              # 零依赖索引校验脚本
└── .github/workflows/
    └── validate.yml              # Push / PR 自动校验工作流
```

## 提交第三方插件

1. 确保 `.akpkg` 插件包根目录包含合法的 `plugin.json`（含 `id`、`name`、`type`、`version`、`minVersion` 等字段），并在 GitHub Release 上传与 `filename` 完全同名的 `.akpkg` 附件。
2. Fork 本仓库并在 `plugins.json` 的 `plugins` 数组中添加插件信息。将包内的 `supportsServer` 和 `minServerVersion` 原样同步。支持服务器的刮削插件使用 `scraper` 类型，服务器通知插件使用 `notification` 类型。
3. 运行本地校验：
   ```bash
   node scripts/validate.mjs
   ```
4. 提交 Pull Request，等待 GitHub Actions 自动校验通过后合并。
