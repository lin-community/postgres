# postgres

纯 Lin（`[pure]`）PostgreSQL v3 线协议客户端（MD5 / SCRAM-SHA-256 / TLS / 连接池 / 参数化查询）。

## 特性

- **零 FFI、全文件 `<= 570L`**（已按语义拆分为 `protocol` / `url_parse` / `pg_errors` / `pg_messages` / `client` / `conn_ops` / `pool`）。
- **SemVer 安全**：依赖已放宽为 `"lin-community/hmac" = ">=0.1.4"`。
- **并发安全**：连接池与事务状态通过 `Channel` / `Mutex` 串行化，过 Linux `--race`。

## 安装与验证

```bash
lin add lin-community/postgres
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
