# Matheus Rodrigues

Backend engineer and independent AI researcher in Espírito Santo, Brazil. I am 18, I build storage
and search systems in **Rust**, and I run **[Meridian](https://meridianpapers.com)**, a small lab
that tests how AI models behave and publishes the data and the limits along with the result.

## Research

### [Meridian](https://meridianpapers.com) · independent AI research

Studies and essays on what language models do when you measure them, written for people outside
the field too.

### [Lastro](https://github.com/MatheusRodriguesST/Lastro) · AI evaluation · Python

Do the sources cited by AI search support what the answer says? Lastro asks the same questions in
English, Spanish and Portuguese and checks each cited sentence. Two exploratory rounds are done.
There is no confirmatory result yet, and the README says what is missing.

## Systems

### [Bedrock](https://github.com/MatheusRodriguesST/Bedrock) · key-value storage engine · Rust

An append-only log with a CRC32 on every record, crash-safe compaction and snapshot reads. One test
kills the process in the middle of a write and checks that no acknowledged write was lost. With
durability settings matched, point reads were about 3× faster than SQLite in my benchmark.

### [Skyfall](https://github.com/SkyfallOS-Labs/SkyfallOS) · voice assistant for macOS · Rust, TypeScript

A voice bar that opens apps, writes notes from dictation and works on the display you pick.

### [Proxima](https://github.com/MatheusRodriguesST/Proxima) · vector search · Rust · in progress

Exact search and a single-layer NSW graph work today, with recall measured against the exact
results. The HNSW layers and the comparison with FAISS come next.

## How I work

- I publish the method with every number.
- I test failures by causing them.
- I say what a project does not do yet.

## Contact

[meridianpapers.com](https://meridianpapers.com) · [@MeridianPapers](https://x.com/MeridianPapers) · Backend at Inbazz
