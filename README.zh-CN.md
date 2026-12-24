# postgres

纯 Lin（`[pure]`）PostgreSQL v3 线协议客户端（MD5 / SCRAM-SHA-256 / TLS / 连接池 / 参数化查询）。

## 特性

- **零 FFI、全文件 `<= 570L`**（已按语义拆分为 `protocol` / `url_parse` / `pg_errors` / `pg_messages` / `client` / `conn_ops` / `pool`）。
- **结构化错误 `PgError`**：`0.2.0` 起所有公开可失败 API（协议编解码、URL 解析、加密/SCRAM、`PgRow` 解码、`PgConn`、`PgPool`）统一返回 `! PgError`（实现 `Eq`、`ToString`）。
- **SemVer 安全**：依赖已更新为 `"lin-community/hmac" = ">=0.2.0"` 与 `"lin-community/tls" = ">=0.3.6"`。
- **并发安全**：连接池与事务状态通过 `Channel` / `Mutex` 串行化，过 Linux `--race`。

## 安装与验证

```bash
lin add lin-community/postgres
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
