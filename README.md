# postgres

English | [简体中文](README.zh-CN.md)

Pure-Lin PostgreSQL v3.0 wire protocol client for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **100% Pure Lin (`[pure]`) & Pure-Lin Dependencies Only**: Pure Lin, depending only on the pure-Lin `lin-community/db` (`>=0.2.0`), `lin-community/tls` (`>=0.5.0`), and `lin-community/smart-socket` (`^0.2.3`) packages; built on Lin's standard library (`std.crypto`, `std.encoding`, `std.strings`, `std.rand`, `std.net` v2, `std.io`). No C/libpq/OpenSSL FFI required. MD5, HMAC-SHA-256, PBKDF2-HMAC-SHA-256, and the SCRAM-SHA-256 state machine run directly on `std.crypto`.
- **`smart-socket` Transport Adapter (`src/smart_transport.lin`)**: Exposes `PgWireProtocol` & `PgWireStartupProtocol` (zero-copy 1-byte tag + 4-byte BE length PG v3 framing on `smart_socket.ReadBuffer`), `DecodePgFramesZeroCopy`, bounded `PgFrameBufferPool`, `SharedBytes` pipelined query batch writers (`EncodePgPipelineBatchShared`, `EncodePgExtendedPipelineShared`), and `SSLRequest` `CustomTransport` hooks (`WrapPgTlsTransport`, `BuildPgSslRequestServerAdapter`, `DialPgSslRequestCustomTransport`).
- **Structured `PgError` everywhere**: All public fallible APIs (protocol codec, URL parser, crypto/SCRAM helpers, `PgRow` decoders, `PgConn`, and `PgPool`) return `! PgError` implementing `Eq` and `ToString` with SQLSTATE helpers.
- **TLS 1.3 (`Plain | Tls` transport)**: `sslmode=require|verify-ca|verify-full` performs PostgreSQL `SSLRequest` negotiation followed by a real TLS 1.3 handshake (X25519MLKEM768/X25519, AES-GCM/ChaCha20-Poly1305). Server certificates and hostnames are verified by default against the system trust store or a custom `rootCaPem`; `serverName` overrides SNI/hostname verification. Bad certificates, hostname mismatches, and plaintext downgrade attempts are always rejected. `sslmode=disable|allow|prefer` use plaintext TCP with zero-copy `std.net` v2 reads/writes.
- **Full PostgreSQL v3.0 Wire Protocol Codec** (target-independent):
  - Frontend messages: `StartupMessage`, `CancelRequest`, `SSLRequest`, `PasswordMessage`, `SASLInitialResponse`, `SASLResponse`, `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Sync`, `Flush`, `Close`, `Terminate`.
  - Incremental backend message decoder: `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `EmptyQueryResponse`, `ErrorResponse` / `NoticeResponse` (structured `Severity`, `Code` SQLSTATE, `Message`, `Detail`, `Hint`, etc.), `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `PortalSuspended`, `NotificationResponse`.
- **Complete Authentication Support**:
  - `trust` (`AuthenticationOk`)
  - `cleartext` (`AuthenticationCleartextPassword`)
  - `MD5` (pure-Lin RFC 1321 MD5 password hashing)
  - `SCRAM-SHA-256` (RFC 5802 / RFC 7677 with PBKDF2-HMAC-SHA-256, OS CSPRNG nonces via `std.rand.RandomBytes`, and constant-time server signature verification)
- **High-Level `std.net` Client (`PgConn`) & Pool (`PgPool`)**:
  - `PgConfig` & `ParseConnUrl("postgres://user:pass@host:5432/db?...")`
  - Simple queries (`Exec`, `Query`, `Ping`)
  - Extended parameterized queries (`QueryParams`, `ExecParams`) and reusable named prepared statements (`Prepare`, `QueryPrepared`, `ExecPrepared`, `ClosePrepared`)
  - Typed `PgValue` (`Null`, `Bool`, `Int`, `Float`, `Text`, `Bytes`, `Json`, `Timestamp`, `Numeric`, `Uuid`, `Array`) and `PgRow` getters (`GetString`, `GetI64`, `GetF64`, `GetBool`, `GetBytes`, `IsNull`, `GetValue`, `*ByName`, `GetOpt*`) with PostgreSQL hex & escape `BYTEA` decoding
  - Transactions (`Begin`, `Commit`, `Rollback`, `TxStatus`) and structured SQLSTATE helpers (`IsUniqueViolation`, `IsForeignKeyViolation`, `IsNotNullViolation`, `IsCheckViolation`, `IsSerializationFailure`, `IsDeadlockDetected`)
  - Bounded connection pool (`PgPool.New`, `Acquire`, `Release`, `Exec`, `Query`, `ExecParams`, `QueryParams`, `Close`) with automatic rollback of uncommitted transactions on release.

## Recent Changes (`0.3.6`)

- **0.3.6**: Migrated `db_pool_adapter.lin` per-connection lock from `Channel[Bool](1)` to `Channel[Unit](1)` (`0 breaking` changes), updated lockfile dependencies (`smart_socket 0.2.10`, `sql_builder 0.1.6`), added permanent negative/security/fault-injection tests (`src/security_fault_test.lin`), and enabled `--ubsan` in CI alongside `--opt speed` and `--race` on Lin `0.22.0`.
- **0.3.3–0.3.5**: Replaced per-field `fixed` BE integer pinning and scalar-emulated `U8x16.EqMask` NUL scanning with zero-pin `@NoGC` big-endian helpers and `@NoGC` 64-bit SWAR NUL scanning (`HasEmbeddedNul`, `ReadCStringAt`); added zero-alloc streaming/reuse APIs (`FieldSpan`, `DecodeDataRowSpansInto`, `BuildExtendedQueryInto`, `EncodeQueryInto`, `PgRow.GetFieldSlice*`); made `PgRow.GetI64`/`GetF64`/`GetBool` zero-allocation on standard wire text values; added per-connection reusable `writeBuf` and zero-alloc `CompactReadBuf`; split large modules to `<= 600L` with `7/7` `// SAFETY:` annotations.

## Performance Benchmarks

Measured on Apple Silicon (`aarch64-macos`), Lin `0.22.0`, `lin bench --opt speed --time 100ms --samples 3 .`:

| Benchmark | Median | Throughput | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: |
| `BenchDecodeDataRowStream` (64 rows × 5 cols) | 99.0 us | 48.1 MB/s | 27.8 KB | 762 |
| `BenchDecodeDataRowStreamSpansInto` (zero-alloc) | **6.0 us** | **799.2 MB/s** | **0 B** | **0** |
| `BenchEncodeExtendedQuery` | 1.2 us | 191.3 MB/s | 301 B | 2 |
| `BenchEncodeExtendedQueryInto` (zero-alloc) | **809.3 ns** | **281.6 MB/s** | **0 B** | **0** |
| `BenchEncodeQueryLarge64KB` | 1.3 us | **13.50 GB/s** | 18.5 KB | 2 |
| `BenchDecodeDataRow64KB` | 2.9 us | **21.16 GB/s** | 64.1 KB | 4 |
| `BenchPgRowGetByName` | 791.0 ns | - | 49 B | 3 |
| `BenchPgRowGetTypedZeroAlloc` (`I64`+`Bool`+`F64`) | **325.8 ns** | - | **0 B** | **0** |
| `BenchPgWireProtocolZeroCopyDecode` | **150.0 ns** | **781.8 MB/s** | 15 B | 1 |
| `BenchSendRecvLoopback64KB` | 38.8 us | **1.57 GB/s** | 0 B | 0 |
| `BenchPbkdf2Scram4096` | 2.1 ms | - | 0 B | 0 |

## Installation

```toml
[dependencies]
"lin-community/postgres" = "0.3.6"
```

```bash
lin fetch
```

Requires Lin `>=0.22.0`. Dependencies: `lin-community/db >=0.2.0`, `lin-community/tls >=0.5.0`, `lin-community/smart-socket ^0.2.3`.

## Quick Start

### Unified `lin-community/db` Handle (`OpenDatabase` / `WrapPool`)

```lin
import db
import postgres

pub fun OpenUnified() -> db.Database ! db.DbError {
	postgres.OpenDatabase("postgres://user:pass@127.0.0.1:5432/app", 8, 4)
}
```

### Connect, Query, Prepared Statements, and Transactions

```lin
import postgres

fun Run() -> Unit ! postgres.PgError {
	var conn = try postgres.PgConn.ConnectUrl("postgres://postgres:secret@127.0.0.1:5432/mydb")
	defer { conn.Close() }

	_ = try conn.Exec("CREATE TABLE IF NOT EXISTS users (id BIGSERIAL PRIMARY KEY, name TEXT UNIQUE NOT NULL, active BOOL NOT NULL)")

	// Parameterized extended query ($1, $2)
	let inserted = try conn.QueryParams(
		"INSERT INTO users (name, active) VALUES ($1, $2) RETURNING id",
		[postgres.PgValue.Text("Alice"), postgres.PgValue.Bool(true)],
	)
	if inserted.rows.Len() > 0 {
		if let .Ok(id) = inserted.rows[0].GetI64(0) {
			Println("Inserted user id: " + I64ToString(id))
		}
	}

	// Transactions & SQLSTATE error handling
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

	// Named prepared statement reuse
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

### Connection Pooling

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

### TLS Connections

```lin
import postgres

fun TlsExample() -> Unit ! postgres.PgError {
	var cfg = postgres.PgConfig.New("db.example.com", 5432, "postgres", "secret", "mydb")
	cfg.sslMode = "verify-full" // requires TLS 1.3; verifies certificate chain + hostname
	cfg.rootCaPem = "-----BEGIN CERTIFICATE-----\n..." // optional custom CA bundle
	cfg.serverName = "db.example.com" // optional SNI/hostname override (defaults to host)
	var conn = try postgres.PgConn.Connect(cfg)
	defer { conn.Close() }
	_ = try conn.Ping()
	.Ok(.())
}
```

`sslmode=require`, `verify-ca`, and `verify-full` all enforce TLS 1.3 with full certificate-chain and hostname verification. If the server replies `N` to `SSLRequest`, the client fails with a downgrade-refusal error and never sends plaintext startup bytes.

## Testing

Default unit and loopback wire-protocol tests run completely offline:

```bash
lin test --no-cache
```

To also run the live PostgreSQL integration test suite (e.g., against PostgreSQL 17 with SCRAM-SHA-256):

```bash
docker run --rm -d --name pg17-test -p 15432:5432 \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_HOST_AUTH_METHOD=scram-sha-256 \
  postgres:17-alpine

LIN_PG_TEST_URL="postgres://postgres:secret@127.0.0.1:15432/postgres" lin test --no-cache -v

docker stop pg17-test
```

## Known Limitations

- **Connect timeout**: `connectTimeoutMs` is passed to `std.net.TcpStream.ConnectWith`; `readTimeoutMs` governs both socket read and write I/O timeouts once connected (including the TLS 1.3 handshake). `TlsClientConfig` defaults to 30 s timeouts when `readTimeoutMs <= 0`.
- **TLS / `sslmode`**: `sslmode=disable`, `allow`, and `prefer` connect over plaintext TCP. `sslmode=require`, `verify-ca`, and `verify-full` require TLS 1.3 with certificate-chain and hostname verification; unknown `sslmode` values are rejected. TLS verification cannot be disabled through `PgConfig`.
- **Soak coverage**: Local verification on Lin `0.22.0` (`aarch64-macos`) includes default, `--opt speed`, `--race`, `--ubsan` test suites plus a 63 s 8-worker concurrent stress + fault-injection run (`46.27M` total ops, `590.6k` loopback pool queries across `11,583` connections, `3.37M` injected faults 100% recovered, `0` unexpected errors, `42.5 MiB` peak RSS). A 24-hour `x86_64-linux` soak test has not yet been run.

## License

Apache-2.0 — see [LICENSE](LICENSE).
