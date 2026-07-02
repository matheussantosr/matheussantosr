# Matheus Rodrigues

Backend engineer working at the layer where performance meets the machine — storage, concurrency,
and the infrastructure that makes AI work in production. 18 years old, based in Brazil, building
in **Rust**.

I learn systems the only way that sticks: **by implementing them**, bottom-up. Each project removes
the abstraction beneath the previous one, so the portfolio reads as one story:

```
Bedrock   durable storage engine        →  the disk layer a database stands on
Proxima   vector database / ANN search  →  a database built for AI workloads
next      LLM gateway + RAG pipeline    →  the serving layer on top
```

## Projects

### [Bedrock](https://github.com/MatheusRodriguesST/Bedrock) — durable key-value storage engine · Rust

A Bitcask-style engine built from an append-only log up: length-prefixed binary format with CRC32
per record, fsync-backed **crash durability** (proven by a test that SIGKILLs the process
mid-write and verifies no acknowledged write is lost), segment compaction behind a crash-safe
manifest, **MVCC snapshot isolation** with snapshot-aware GC, and a hand-rolled HTTP/1.1 API over
`std::net` — no frameworks anywhere. Benchmarked against SQLite at **matched durability**:
point reads ~3× faster.

### [Proxima](https://github.com/MatheusRodriguesST/Proxima) — vector database / ANN engine · Rust · in progress

The successor to Bedrock, in the domain backend work values most: AI infrastructure. Exact
brute-force kNN first — the recall = 1.0 oracle — then the **NSW/HNSW** graph, built in small
verifiable stages against that oracle. The deliverable is the trade-off every vector database
lives on, **measured**: a recall × latency curve versus FAISS on a standard dataset, never
"it's fast" on its own.

## How I work

- **Every performance claim ships with a measurement** — benchmarks with stated methodology, or it
  doesn't get claimed.
- **Failure is a test case** — crash recovery is demonstrated by killing the process, not asserted.
- **Guarantees are documented honestly** — what survives a crash vs. a clean restart, what the
  isolation level actually is, and what the engine deliberately does *not* do yet.
- **CI on every push** — build, tests, clippy, fmt.

## Contact

📍 Espírito Santo, Brazil · 💼 Backend @ Inbazz
