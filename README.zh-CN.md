# postgres

[English](README.md) | 简体中文

纯 Lin（`[pure]`）PostgreSQL v3.0 线协议客户端库，适用于 [Lin](https://github.com/linlang-dev/lin) 语言。

## 特性

- **100% 纯 Lin（`[pure]`）与纯 Lin 依赖**：仅依赖纯 Lin 包 `lin-community/db`（`>=0.2.0`）、`lin-community/tls`（`>=0.5.0`）与 `lin-community/smart-socket`（`^0.2.3`），基于标准库（`std.crypto`、`std.encoding`、`std.strings`、`std.rand`、`std.net` v2、`std.io`）构建，无需 C/libpq/OpenSSL FFI。MD5、HMAC-SHA-256、PBKDF2-HMAC-SHA-256 与 SCRAM-SHA-256 状态机直接运行在 `std.crypto` 上。
- **`smart-socket` 传输适配器（`src/smart_transport.lin`）**：提供 `PgWireProtocol` 与 `PgWireStartupProtocol`（基于 `smart_socket.ReadBuffer` 的 1 字节类型标签 + 4 字节大端长度 PG v3 零拷贝分帧）、`DecodePgFramesZeroCopy`、有界 `PgFrameBufferPool`、`SharedBytes` 管线化查询批写（`EncodePgPipelineBatchShared`、`EncodePgExtendedPipelineShared`）以及 `SSLRequest` `CustomTransport` 升级钩子（`WrapPgTlsTransport`、`BuildPgSslRequestServerAdapter`、`DialPgSslRequestCustomTransport`）。
- **全面结构化错误 `PgError`**：所有公开可失败 API（协议编解码、URL 解析、加密/SCRAM 辅助、`PgRow` 解码、`PgConn`、`PgPool`）统一返回 `! PgError`（实现 `Eq` 与 `ToString`），内置 SQLSTATE 辅助判断。
- **TLS 1.3（`Plain | Tls` 传输层）**：`sslmode=require|verify-ca|verify-full` 执行 PostgreSQL `SSLRequest` 协商与真实 TLS 1.3 握手（X25519MLKEM768/X25519、AES-GCM/ChaCha20-Poly1305）。默认通过系统根证书或自定义 `rootCaPem` 校验证书链与主机名，`serverName` 可覆盖 SNI/主机名校验；证书错误、主机名不匹配与明文降级尝试一律拒绝。`sslmode=disable|allow|prefer` 使用零拷贝 `std.net` v2 明文 TCP。
- **完整 PostgreSQL v3.0 线协议编解码器**（目标平台无关）：
  - 前端消息：`StartupMessage`、`CancelRequest`、`SSLRequest`、`PasswordMessage`、`SASLInitialResponse`、`SASLResponse`、`Query`、`Parse`、`Bind`、`Describe`、`Execute`、`Sync`、`Flush`、`Close`、`Terminate`。
  - 增量后端消息解码器：`Authentication*`、`ParameterStatus`、`BackendKeyData`、`ReadyForQuery`、`RowDescription`、`DataRow`、`CommandComplete`、`EmptyQueryResponse`、`ErrorResponse` / `NoticeResponse`（含 `Severity`、`Code` SQLSTATE、`Message`、`Detail`、`Hint`）、`ParseComplete`、`BindComplete`、`CloseComplete`、`NoData`、`ParameterDescription`、`PortalSuspended`、`NotificationResponse`。
- **完整认证支持**：`trust`、`cleartext`、`MD5`（纯 Lin RFC 1321）与 `SCRAM-SHA-256`（RFC 5802 / RFC 7677，含 PBKDF2-HMAC-SHA-256、`std.rand.RandomBytes` 随机 nonce 与恒定时间服务端签名校验）。
- **高层 `std.net` 客户端（`PgConn`）与连接池（`PgPool`）**：
  - `PgConfig` 与 `ParseConnUrl("postgres://user:pass@host:5432/db?...")`。
  - 简单查询（`Exec`、`Query`、`Ping`）、扩展参数化查询（`QueryParams`、`ExecParams`）与可复用命名预处理语句（`Prepare`、`QueryPrepared`、`ExecPrepared`、`ClosePrepared`）。
  - 类型化 `PgValue`（`Null`、`Bool`、`Int`、`Float`、`Text`、`Bytes`、`Json`、`Timestamp`、`Numeric`、`Uuid`、`Array`）与 `PgRow` 读取器（`GetString`、`GetI64`、`GetF64`、`GetBool`、`GetBytes`、`IsNull`、`GetValue`、`*ByName`、`GetOpt*`），支持 PostgreSQL hex/escape `BYTEA` 解码。
  - 事务（`Begin`、`Commit`、`Rollback`、`TxStatus`）与 SQLSTATE 辅助方法（`IsUniqueViolation`、`IsForeignKeyViolation`、`IsNotNullViolation`、`IsCheckViolation`、`IsSerializationFailure`、`IsDeadlockDetected`）。
  - 有界连接池（`PgPool.New`、`Acquire`、`Release`、`Exec`、`Query`、`ExecParams`、`QueryParams`、`Close`），归还时自动回滚未提交事务。

## 近期变更（`0.3.6`）

- **`0.3.6`**：将 `db_pool_adapter.lin` 单连接锁从 `Channel[Bool](1)` 迁移至 `Channel[Unit](1)`（`0 breaking` 变更），更新锁文件依赖（`smart_socket 0.2.10`、`sql_builder 0.1.6`），新增常驻安全/异常/故障注入测试集（`src/security_fault_test.lin`），并在 Lin `0.22.0` CI 中补齐 `--ubsan` 验证。
- **`0.3.3–0.3.5`**：将逐字段 `fixed` 大端整数读取与标量模拟的 `U8x16.EqMask` NUL 扫描替换为无 pin `@NoGC` 大端编解码与 `@NoGC` 64 位 SWAR NUL 扫描（`HasEmbeddedNul`、`ReadCStringAt`）；新增零分配流式解码与缓冲复用 API（`FieldSpan`、`DecodeDataRowSpansInto`、`BuildExtendedQueryInto`、`EncodeQueryInto`、`PgRow.GetFieldSlice*`）；实现 `PgRow.GetI64`/`GetF64`/`GetBool` 标准文本路径零分配；为 `PgConn` 增加复用写缓冲 `writeBuf` 与原地零分配 `CompactReadBuf`；完成超大模块拆分（非测试文件 `<= 600L`）与 `7/7` `// SAFETY:` 审计。

## 性能基准

测于 Apple Silicon（`aarch64-macos`）、Lin `0.22.0`，`lin bench --opt speed --time 100ms --samples 3 .`：

| 基准 | 中位数 | 吞吐 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: |
| `BenchDecodeDataRowStream`（64 行 × 5 列） | 99.0 us | 48.1 MB/s | 27.8 KB | 762 |
| `BenchDecodeDataRowStreamSpansInto`（零分配） | **6.0 us** | **799.2 MB/s** | **0 B** | **0** |
| `BenchEncodeExtendedQuery` | 1.2 us | 191.3 MB/s | 301 B | 2 |
| `BenchEncodeExtendedQueryInto`（零分配） | **809.3 ns** | **281.6 MB/s** | **0 B** | **0** |
| `BenchEncodeQueryLarge64KB` | 1.3 us | **13.50 GB/s** | 18.5 KB | 2 |
| `BenchDecodeDataRow64KB` | 2.9 us | **21.16 GB/s** | 64.1 KB | 4 |
| `BenchPgRowGetByName` | 791.0 ns | - | 49 B | 3 |
| `BenchPgRowGetTypedZeroAlloc`（`I64`+`Bool`+`F64`） | **325.8 ns** | - | **0 B** | **0** |
| `BenchPgWireProtocolZeroCopyDecode` | **150.0 ns** | **781.8 MB/s** | 15 B | 1 |
| `BenchSendRecvLoopback64KB` | 38.8 us | **1.57 GB/s** | 0 B | 0 |
| `BenchPbkdf2Scram4096` | 2.1 ms | - | 0 B | 0 |

## 安装

```toml
[dependencies]
"lin-community/postgres" = "0.3.6"
```

```bash
lin fetch
```

要求 Lin `>=0.22.0`。依赖：`lin-community/db >=0.2.0`、`lin-community/tls >=0.5.0`、`lin-community/smart-socket ^0.2.3`。

## 快速开始

### 统一 `lin-community/db` 句柄（`OpenDatabase` / `WrapPool`）

```lin
import db
import postgres

pub fun OpenUnified() -> db.Database ! db.DbError {
	postgres.OpenDatabase("postgres://user:pass@127.0.0.1:5432/app", 8, 4)
}
```

### 连接、查询、预处理语句与事务

```lin
import postgres

fun Run() -> Unit ! postgres.PgError {
	var conn = try postgres.PgConn.ConnectUrl("postgres://postgres:secret@127.0.0.1:5432/mydb")
	defer { conn.Close() }

	_ = try conn.Exec("CREATE TABLE IF NOT EXISTS users (id BIGSERIAL PRIMARY KEY, name TEXT UNIQUE NOT NULL, active BOOL NOT NULL)")

	// 参数化扩展查询（$1, $2）
	let inserted = try conn.QueryParams(
		"INSERT INTO users (name, active) VALUES ($1, $2) RETURNING id",
		[postgres.PgValue.Text("Alice"), postgres.PgValue.Bool(true)],
	)
	if inserted.rows.Len() > 0 {
		if let .Ok(id) = inserted.rows[0].GetI64(0) {
			Println("Inserted user id: " + I64ToString(id))
		}
	}

	// 事务与 SQLSTATE 错误判断
	try conn.Begin()
	match conn.ExecParams("INSERT INTO users (name, active) VALUES ($1, $2)", [postgres.PgValue.Text("Alice"), postgres.PgValue.Bool(true)]) {
		.Ok(_) => try conn.Commit()
		.Err(err) => {
			if err.IsUniqueViolation() {
				Println("Duplicate user (SQLSTATE 23505): " + err.message)
			}
			try conn.Rollback()
		}
	}

	// 命名预处理语句复用
	_ = try conn.Prepare("find_user", "SELECT id, name, active FROM users WHERE name = $1")
	let res = try conn.QueryPrepared("find_user", [postgres.PgValue.Text("Alice")])
	if res.rows.Len() > 0 {
		if let .Ok(name) = res.rows[0].GetStringByName("name") {
			Println("Found: " + name)
		}
	}
	try conn.ClosePrepared("find_user")
	.Ok(.())
}

pub fun Main() -> I64 {
	match Run() {
		.Ok(_) => 0
		.Err(e) => {
			Println(e.ToString())
			1
		}
	}
}
```

### 连接池

```lin
import postgres

fun PoolExample() -> Unit ! postgres.PgError {
	let cfg = postgres.PgConfig.New("127.0.0.1", 5432, "postgres", "secret", "mydb")
	var pool = postgres.PgPool.New(cfg, 8)
	defer { pool.Close() }

	let res = try pool.QueryParams("SELECT $1::bigint + $2::bigint AS total", [postgres.PgValue.Int(20), postgres.PgValue.Int(22)])
	if res.rows.Len() > 0 {
		if let .Ok(total) = res.rows[0].GetI64ByName("total") {
			Println("Total: " + I64ToString(total))
		}
	}
	.Ok(.())
}
```

### TLS 连接

```lin
import postgres

fun TlsExample() -> Unit ! postgres.PgError {
	var cfg = postgres.PgConfig.New("db.example.com", 5432, "postgres", "secret", "mydb")
	cfg.sslMode = "verify-full" // 强制 TLS 1.3，校验证书链与主机名
	cfg.rootCaPem = "-----BEGIN CERTIFICATE-----\n..." // 可选自定义 CA 证书包
	cfg.serverName = "db.example.com" // 可选 SNI/主机名覆盖（默认取 host）
	var conn = try postgres.PgConn.Connect(cfg)
	defer { conn.Close() }
	_ = try conn.Ping()
	.Ok(.())
}
```

`sslmode=require`、`verify-ca` 与 `verify-full` 均强制启用 TLS 1.3 并校验完整证书链与主机名。若服务端对 `SSLRequest` 回复 `N`，客户端立即返回拒绝降级错误，绝不发送明文启动字节。

## 测试与验证

```bash
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .

# 可选：针对 PostgreSQL 17（SCRAM-SHA-256）运行集成测试
docker run --rm -d --name pg17-test -p 15432:5432 \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_HOST_AUTH_METHOD=scram-sha-256 \
  postgres:17-alpine

LIN_PG_TEST_URL="postgres://postgres:secret@127.0.0.1:15432/postgres" lin test --no-cache -v

docker stop pg17-test
```

## 已知限制

- **连接超时**：`connectTimeoutMs` 传递给 `std.net.TcpStream.ConnectWith`；建立连接后 `readTimeoutMs` 同时控制读写 IO 超时（含 TLS 1.3 握手）。当 `readTimeoutMs <= 0` 时，`TlsClientConfig` 默认使用 30 秒超时。
- **TLS / `sslmode`**：`sslmode=disable`、`allow` 与 `prefer` 走明文 TCP；`sslmode=require`、`verify-ca` 与 `verify-full` 要求 TLS 1.3 并强制校验证书链与主机名；未知 `sslmode` 直接拒收，且 `PgConfig` 不提供关闭 TLS 校验的选项。
- **长稳压测覆盖**：本地已在 Lin `0.22.0`（`aarch64-macos`）完成默认、`--opt speed`、`--race`、`--ubsan` 全量测试及 63 秒 8 协程并发压测与故障注入验证（`46.27M` 总操作、`590.6k` 回环连接池查询覆盖 `11,583` 次连接、`3.37M` 次故障注入 100% 恢复、`0` 意外错误、峰值 RSS `42.5 MiB`）；24 小时 `x86_64-linux` 浸泡测试尚未执行。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
