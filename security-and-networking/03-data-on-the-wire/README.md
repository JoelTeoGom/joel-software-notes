# Data on the wire: framing, serialization, columnar and compression

> What actually travels between a client and a database: a TCP byte stream, framed into messages, carrying data serialized as text or binary, by rows or by columns, maybe compressed. Why JSON costs more than protobuf, why a columnar format costs even less, and when compression pays.

**What you'll learn**

- What TCP guarantees, what it doesn't (message boundaries), and why every protocol on top has to frame its messages.
- That a port is just configuration, and how each database sets it.
- What "binary format" means, when JSON is also "just bytes".
- What serializing is, and what protobuf does differently from JSON, byte by byte.
- Row vs columnar layouts, and why columnar decodes with a single copy and compresses better.
- That transport (HTTP, HTTP/2, a native protocol) and payload format (JSON, protobuf, Native) are separate choices.
- How LZ4 compresses, and when compression is worth its CPU: latency vs throughput vs bandwidth.
- Request/response vs full-duplex vs multiplexed protocols, and why a client reads while it writes.

**Before reading**: [HTTPS](../02-https/README.md) (TLS sits between TCP and the protocols here) and [load balancers](../../platform-infra/05-load-balancers/README.md).

The running example is [ch-go](https://github.com/ClickHouse/ch-go), the low-level Go client for ClickHouse, which speaks ClickHouse's native protocol over TCP. File and line references are to commit `d9ee203`. The same ideas show up in [monitoring and alerting](../../system-design/06-monitoring-and-alerting/README.md): batch, serialize with protobuf, compress.

---

## 1. TCP gives you a byte stream, not messages

![TCP gives you a byte stream](diagrams/01-tcp-byte-stream.png)

TCP is part of the kernel's network stack. Your program doesn't load anything: it calls `socket()`, `connect()`, `write()` and `read()`. On Linux, the only loadable pieces are the congestion control algorithms (the `tcp_bbr` module, for example).

What TCP guarantees:

1. **A connection** between two sockets, `ip:port <-> ip:port`.
2. **Reliability.** Lost segments are retransmitted.
3. **Order.** Bytes arrive in the order they were sent.
4. **Flow control**: don't overflow the **receiver**. The receiver advertises a window ("I have room for X more bytes") and the sender never has more than that in flight.
5. **Congestion control**: don't overflow the **network**. When packets get lost or the RTT grows, the sender slows down (Cubic, BBR).

Flow control and congestion control are easy to mix up. The first protects the other machine, the second protects the path between you.

What TCP **doesn't** give you: **message boundaries**. Two `write()` calls of 100 and 50 bytes can arrive as one `read()` of 150, or as 30 + 120. TCP only sees a stream of bytes.

So every protocol on top **frames** its messages: each one starts with something that says what it is and how long it is. In ClickHouse's native protocol, a packet starts with its code as a uvarint (`Data`, `Progress`, `Exception`, `EndOfStream`...), followed by fields whose size is either fixed or written before them. Strings go as length + bytes. The reader always knows how many bytes come next. In ch-go that's the `proto` package: `proto.Buffer` to write, `proto.Reader` to read.

Almost every client-server database works like this: TCP underneath, its own framed protocol on top (MySQL's protocol, the Postgres wire protocol, ClickHouse native). Embedded databases like SQLite don't touch the network at all.

## 2. A port is configuration, not part of the database

![A port is configuration](diagrams/02-ports.png)

A server process calls `bind()` + `listen()` on the address and port its config file says. The default ports (3306 MySQL, 5432 Postgres, 9000 ClickHouse) are just conventions. The client has to dial whatever the server is listening on.

ClickHouse listens on one port per protocol:

| Port | Protocol |
|---|---|
| 9000 | Native TCP (what ch-go speaks) |
| 9440 | Native TCP with TLS |
| 8123 | HTTP |
| 8443 | HTTPS |

ClickHouse Cloud only exposes the TLS ports. ch-go's defaults are `DefaultHost = "127.0.0.1"` and `DefaultPort = 9000` (`client.go:383-384`).

The other half of the socket is the **listen address**: `127.0.0.1` only accepts connections from the same machine, `0.0.0.0` from every interface. MySQL calls it `bind-address`, Postgres `listen_addresses`, ClickHouse `listen_host`.

Two tricks worth knowing:

- **Docker port mapping.** With `docker run -p 19000:9000 clickhouse/clickhouse-server`, ClickHouse still listens on 9000 inside the container; your machine exposes it on 19000. You change the client's address, not the server's config.
- **Port 0.** `net.Listen("tcp4", "127.0.0.1:0")` asks the kernel for any free port. ch-go's test helper `cht` does this (`cht/cht.go:79`), reads the port it got, closes the listener and writes that port into a generated `config.xml` (`tcp_port`, `http_port`) before starting `clickhouse server`. That way many test servers run in parallel. There's a small race: between closing and starting, another process could take the port. Fine for tests.

MySQL and Postgres also accept **Unix domain sockets**: a file like `/var/run/postgresql/.s.PGSQL.5432` instead of `ip:port`. Same machine only, and there's no TCP underneath. ch-go always uses TCP.

## 3. Text vs binary: what each byte means

![Text vs binary](diagrams/03-text-vs-binary.png)

On the wire everything is bytes, JSON included. The difference is **what each byte represents**.

- **Text format** (JSON, CSV, XML, HTTP/1.1 headers): every byte is a **character** in some encoding (ASCII, UTF-8). You can open it in an editor and read it.
- **Binary format** (protobuf, ClickHouse Native, a PNG): the bytes are **the values themselves**, the way the machine stores them: integers in two's complement, floats in IEEE 754. Open it in an editor and you see garbage.

| Value | As text | As binary |
|---|---|---|
| 200 | `32 30 30` (the characters `'2' '0' '0'`) | `C8` as UInt8 |
| 1234567890 | `31 32 33 34 35 36 37 38 39 30` (10 bytes) | `D2 02 96 49` as UInt32, little-endian |

What matters is the work the CPU does. A text number has to be **parsed** before you can add it to anything: for every digit, `n = n*10 + (c - '0')`. A binary number already **is** the integer as a register holds it: you load it and you're done.

Little-endian means the lowest byte goes first: `0x499602D2` is written `D2 02 96 49`. x86 and ARM are little-endian, and so is ClickHouse's wire format. That's what makes the trick in section 5 possible.

## 4. Serializing: JSON vs protobuf

![JSON vs Protobuf](diagrams/04-json-vs-protobuf.png)

**Serializing** is turning a structure in memory (structs, slices, pointers spread over the heap) into a flat sequence of bytes that the other side can rebuild. A pointer means nothing on another machine, so the data has to be laid out flat. There's always a contract: either both sides know the schema, or the format describes itself.

Both JSON and protobuf serialize. The same row, `user_id = 1234567890, status = 200`:

**JSON, 35 bytes of text.** It describes itself, so no schema is needed.

```
{"user_id":1234567890,"status":200}
```

- The field names travel in **every** row.
- Numbers travel as digits and have to be parsed.
- The parser looks at every byte to find where each token ends: quotes, escapes (`\"`, `é`), commas, braces.
- In Go, `encoding/json` also uses reflection at runtime to discover the struct's fields.

**Protobuf, 9 bytes.** Both sides share this schema:

```proto
message Row {
  int64 user_id = 1;
  int32 status  = 2;
}
```

```
08  D2 85 D8 CC 04   10  C8 01
│   └─ 1234567890    │   └─ 200
│      varint, 5 B   └─ tag: field 2
└─ tag: field 1
```

- **Numbers instead of names.** Each value starts with a tag: `(field_number << 3) | wire_type`. Field 1 as a varint is `1<<3 | 0 = 0x08`, field 2 is `0x10`. The name `user_id` only exists in the `.proto`.
- **Varints.** Seven bits of value per byte, and the high bit says "another byte follows". 5 is `05`, 200 is `C8 01`, 1234567890 takes 5 bytes instead of 8. Decoding is a few shifts and ORs.
- **Lengths up front.** Strings and nested messages go as tag + length + bytes, so the parser knows how far to jump without scanning.
- **Generated code.** `protoc` generates the encode and decode code for your types, so nothing is discovered at runtime.

Why keep tags at all, if both sides know the schema? **Schema evolution.** You can add field 3 tomorrow, and an old reader skips a tag it doesn't know. Fields can be missing or arrive in any order.

Why does everyone use JSON, then? It's readable, it describes itself, browsers speak it natively, and you can debug it with `curl`. In most APIs the bottleneck is the database, not serialization. When you move real volume (metrics from thousands of pods, analytics inserts) the cost shows.

## 5. Row vs columnar

![Row vs columnar](diagrams/05-row-vs-columnar.png)

JSON and protobuf serialize **by rows**: car 1 with all its fields, then car 2 with all its fields... The structure repeats for every record.

A **columnar** format declares the structure once and stores each column's values together. A ClickHouse Native block for 100 cars:

```
block header: 4 columns, 100 rows
"brand"   String  -> Seat, BMW, Seat, ..., Audi       100 values
"wheels"  UInt8   -> 4, 4, 4, ..., 4                  100 bytes in a row
"doors"   UInt8   -> 5, 3, 5, ..., 5                  100 bytes in a row
"engine"  String  -> 1.6 TDI, 3.0 S58, ..., 2.0 TFSI
```

Car N is position N-1 in every column. The name and type of each column travel **once per block**, so there's nothing per value: a UInt64 column of N rows is exactly `N × 8` bytes. That header is what ch-go checks when it reads a result: for each column, name, then type, then data (`Results.DecodeResult`, `proto/results.go:82`).

That's why ch-go is fast. In `proto/col_uint64_unsafe_gen.go`:

```go
func (c *ColUInt64) DecodeColumn(r *Reader, rows int) error {
	*c = append(*c, make([]uint64, rows)...)
	s := *(*slice)(unsafe.Pointer(c))     // reinterpret the []uint64...
	s.Len *= 8
	s.Cap *= 8
	dst := *(*[]byte)(unsafe.Pointer(&s)) // ...as a []byte over the same array
	return r.ReadFull(dst)                 // read from the socket straight into it
}
```

There's no loop per value: the bytes go from the socket straight into the slice's backing array. It works because the wire is little-endian, like the CPU. Encoding (`EncodeColumn`) is one `copy`.

Variable-length values still need framing. `ColStr.EncodeColumn` (`proto/col_str.go:70`) writes each string as its length in a uvarint, then the bytes.

A detail that ties sections 4 and 5 together: the small `BlockInfo` header in front of each block uses **field numbers**, like protobuf tags (`proto/block.go:30`), so it can evolve. The column data behind it has no tags at all, because the header already said what's coming. The part that might change gets tags; the bulk data stays raw.

## 6. Transport and payload format are separate choices

![Transport vs format](diagrams/06-transport-vs-format.png)

"HTTP vs protobuf" isn't a real choice: they are different layers. HTTP doesn't care what bytes are in the body.

| System | Payload | Protocol | Transport |
|---|---|---|---|
| A typical REST API | JSON | HTTP/1.1 | TCP |
| Prometheus `remote_write` | protobuf + snappy | HTTP POST | TCP |
| gRPC | protobuf | HTTP/2 | TCP |
| ClickHouse HTTP interface | Native, JSON, CSV... | HTTP on 8123 | TCP |
| ch-go | Native blocks, LZ4 | ClickHouse packets on 9000 | TCP |

`remote_write` is a plain `POST` whose body is a protobuf `WriteRequest` compressed with snappy, with `Content-Type: application/x-protobuf` and `Content-Encoding: snappy`. The server reads the headers, decompresses, decodes. Still plain HTTP. That's the "HTTP with serialized, compressed data" option in the monitoring exercise.

**Why gRPC is called fast.** Two things add up:

1. **Protobuf** instead of JSON (section 4).
2. **HTTP/2** instead of HTTP/1.1: binary frames instead of text headers, compressed headers (HPACK), many concurrent streams on one long-lived connection, and streaming in both directions.

When someone says "gRPC is X times faster than REST", they're usually comparing it with JSON over HTTP/1.1. Most of the gain comes from the payload format and the reused connection.

**What a native protocol adds over HTTP**, in ClickHouse's case:

- **A session with state.** One handshake when the connection opens (protocol version, user, settings), and no headers on every request after that.
- **Packets in both directions during one query.** While data blocks flow, the server can send `Progress`, `Log`, `ProfileEvents` or an `Exception`, and the client can send `Cancel`. Section 9 goes into this.

## 7. Compression removes repetition

![Compression](diagrams/07-compression.png)

Compressing means **removing redundancy**. It isn't hashing: the output can be turned back into the input exactly.

- **LZ4** (ClickHouse's default) finds byte sequences it has already seen and replaces them with "copy L bytes from D positions back". A copy can overlap itself (`copy 12 from 3 back` after `200` produces `200200200200`), which is how runs are stored. Internally it uses a hash table of recent bytes to find matches fast, which is probably where the "it's a hash" intuition comes from.
- **ZSTD** does the same kind of matching and then adds **entropy coding**: frequent symbols get shorter bit codes. Better ratio, more CPU.

Rough single-core numbers from the LZ4 benchmarks: LZ4 compresses at around 780 MB/s and decompresses at around 5 GB/s. ZSTD at level 1 compresses at around 500 MB/s and decompresses at around 1.4 GB/s, with a better ratio. LZ4's decompression is faster than almost any network, which is why it's the default.

**Columnar compresses better.** A column has one type and similar values side by side (`200, 200, 200, 404, 200...`), so the matches are long. A row interleaves types, so matches are shorter and rarer.

In the native protocol each compressed block has a header (ch-go's `compress/compress.go:47-49`):

| Field | Size |
|---|---|
| Checksum (CityHash128) | 16 B |
| Method (`0x82` LZ4, `0x90` ZSTD) | 1 B |
| Compressed size | 4 B |
| Uncompressed size | 4 B |

then the compressed data. There is a hash here, but it's a **checksum**: it only detects corruption.

## 8. Latency, throughput and bandwidth

![When compression pays](diagrams/08-when-compression-pays.png)

Three terms that get mixed up:

- **Bandwidth**: the most bytes per second the link can carry.
- **Throughput**: what you actually move, in bytes/s or rows/s.
- **Latency**: how long one operation takes, end to end.

Sending a payload takes roughly:

```
time ≈ RTT + bytes / bandwidth + compress CPU + decompress CPU
```

Compression shrinks `bytes`, so it shrinks the second term, at the cost of the last two. With the same bandwidth you move more rows per second: **throughput goes up**.

Whether it pays depends on which term dominates. With 100 MB, a 4x ratio and the LZ4 numbers above:

| Link | Raw | LZ4 |
|---|---|---|
| 100 Mbit/s across regions | 8 s | ≈ 2.2 s (0.13 s compress + 2 s on the wire + a little decompress) |
| Loopback on the same machine, several GB/s | ≈ 20 ms | ≈ 155 ms, almost all of it compressing |

On a slow or paid link (cross-region, cloud egress) compression wins, and the egress bill shrinks too. On localhost it only adds time. Treat the numbers as orders of magnitude: they depend on the data and the CPU.

**Batching** works on the same formula: it spreads the fixed costs (a header, a round trip, a syscall) over many rows. ch-go's batch is the `Block`.

## 9. Request/response, full-duplex, multiplexed

![Duplex and multiplexing](diagrams/09-duplex-and-multiplexing.png)

TCP is always full-duplex: both sides can write at the same time. What changes is what the protocol on top allows.

- **HTTP/1.1: request, then response.** Keep-alive reuses the connection, but each request waits for the previous response.
- **ClickHouse native: both directions within one query.** During an `INSERT`, the client sends `Query`, the server answers with an empty `Data` block holding the table's column names and types, then the client streams data blocks while the server can send `Progress`, `ProfileEvents`, `Log` or an `Exception`. An empty block from the client means "no more data", and the server ends with `EndOfStream`.
- **HTTP/2 and gRPC: multiplexed.** Every frame carries a stream ID, so many requests share one connection and responses come back in any order.

The native protocol is full-duplex but **not multiplexed**: one query per connection at a time. That's why a `ch.Client` is one connection, isn't safe across goroutines, and `chpool` exists for concurrency.

That's also why `Client.Do` (`query.go:616`) runs **two goroutines** in an `errgroup`: one sends (`sendQuery`, then `sendInput` for the blocks) and one receives (a loop that decodes `Data` blocks and handles everything else). If one fails, the shared context is cancelled and the other stops. Reading while writing matters for two reasons:

1. **Deadlock.** If nobody reads, your socket's receive buffer fills, the TCP window drops to 0, and the server blocks writing to you. If it then stops reading your data, your `write()` blocks too, and both sides wait forever.
2. **Fail fast.** An `Exception` at block 3 shows up right away, not after you've sent the last block.

Cancelling sends a `Cancel` packet (`cancelQuery`, `query.go:27`). It uses its own `proto.Buffer` instead of the client's shared one, to avoid a data race with the goroutine that's sending.

All diagrams on one canvas: [`diagrams/data-on-the-wire.excalidraw`](diagrams/data-on-the-wire.excalidraw).

---

## Key takeaways

- TCP gives you a reliable, ordered **byte stream**, not messages. Every protocol on top frames its messages with a type and a length.
- Flow control protects the receiver; congestion control protects the network.
- A port and a listen address are configuration. Defaults are conventions.
- Everything is bytes. "Binary" means the bytes are the values; "text" means the bytes are characters that spell them, and they have to be parsed.
- Serializing turns memory into a flat byte sequence. JSON repeats names and spells numbers out; protobuf sends field numbers and varints against a shared schema, and keeps tags for schema evolution.
- Columnar declares the structure once per block and keeps one type together: decoding can be a single copy, and compression finds long matches.
- Transport and payload format are separate choices: HTTP can carry protobuf, and gRPC is protobuf over HTTP/2.
- Compression trades CPU for bytes on the wire. It pays when the network is the bottleneck or costs money, not on localhost.
- Full-duplex isn't the same as multiplexed. The ClickHouse native protocol is full-duplex within one query but runs one query per connection, so clients read and write in parallel and use pools for concurrency.

## Interview cheat sheet

**Q: What does TCP guarantee, and what doesn't it?**
A: A connection, reliable delivery with retransmissions, in-order bytes, flow control and congestion control. It doesn't preserve message boundaries, so the application protocol has to frame its messages (a type plus a length, or a delimiter).

**Q: Flow control vs congestion control?**
A: Flow control keeps the sender from overflowing the receiver's buffer (the receive window). Congestion control keeps it from overflowing the network (Cubic, BBR react to loss and RTT).

**Q: Why is protobuf smaller and faster than JSON?**
A: It sends field numbers instead of names, encodes integers as compact varints instead of digits, puts lengths in front of strings and nested messages so nothing has to be scanned, and uses generated code instead of runtime reflection.

**Q: Why does protobuf keep tags if both sides have the schema?**
A: For schema evolution: new fields can be added, old readers skip unknown tags, and fields can be missing or in any order.

**Q: Why are columnar formats good for analytics?**
A: The structure is declared once per block and values of one type sit together, so fixed-width columns decode with a single memory copy, compression finds long matches, and a query only reads the columns it needs.

**Q: Is gRPC faster because it isn't HTTP?**
A: No, gRPC is HTTP/2. The gain comes from protobuf instead of JSON and from HTTP/2: binary frames, header compression, and many streams on one long-lived connection.

**Q: When is compression not worth it?**
A: When the network isn't the bottleneck: on loopback or a fast local network, compressing can take longer than sending the raw bytes. It wins across regions, on slow links, and when egress costs money.

**Q: Why does a database client read and write at the same time during an insert?**
A: To see server messages (progress, errors) while it sends, and to avoid a deadlock where both sides block on full TCP buffers because nobody is reading.

## Further reading

- [Protocol Buffers encoding](https://protobuf.dev/programming-guides/encoding/): tags, varints and wire types, byte by byte.
- [ch-go](https://github.com/ClickHouse/ch-go): the `proto` and `compress` packages, and `query.go`.
- [LZ4](https://github.com/lz4/lz4): the format and the benchmark table.
- [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293): TCP.
- [RFC 9113](https://www.rfc-editor.org/rfc/rfc9113): HTTP/2 framing and streams.
