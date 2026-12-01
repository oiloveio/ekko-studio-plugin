# Himalaya 邮箱插件 0.3.0

适配 Himalaya 3.0.0，保留 2.x 兼容。插件不包含 CLI，只查询账号、文件夹、邮件列表、搜索和正文；不发送邮件，读取不传 `--seen`。

## 升级

将本目录作为服务器本地插件源，升级现有 `himalaya-mail`，无需删除原插件。若要并行保留 2.x，在插件全局配置填 3.0 的 CLI 绝对路径 `executable`；留空沿用 Studio 的 PATH。可选 `configPath` 指向单独的 TOML 文件；留空使用 CLI 默认配置。先备份旧配置，3.0 对未知字段及多个默认账号的处理更严格，插件不会自动改写配置。回滚可改回原 CLI/TOML，或重新安装原插件固定提交。

在「邮箱连接」核对实际 CLI 版本和文件夹访问；页面不读取正文。每个 Studio 用户可保存首选账号，显式 `account` 优先，但 CLI 凭据仍由 Studio 进程的系统账号共享。

## 搜索与输出

- 3.x 示例 `{"action":"search","query":"subject:发票"}`，短语 `subject:"月度 发票"`；2.x 示例 `{"action":"search","query":"subject 发票"}`。
- 查询原样传给 CLI，不静默翻译；工具保留原生 JSON，包括 3.x 的 camelCase、分页与消息结构。调用方不能假定两代 JSON 结构完全相同。
- `npm test`；使用非默认二进制时传 `TEST_HIMALAYA_BINARY=/绝对路径/himalaya npm test`。
- 上游：[v3.0.0](https://github.com/pimalaya/himalaya/releases/tag/v3.0.0)，提交 `24f28e0f0a98d646cc72f68680891e8e1aa5ff29`。
