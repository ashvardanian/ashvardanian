# Hey, I'm Ash — I Love Building Infrastructure

- Building [Unum Cloud](https://unum.cloud) since 2015.
- Computer Science & AI researcher (unpublished, by choice).
- Twice an Astrophysics dropout, lifelong Bioinformatics fan.
- Investing in deep-tech, cloud, & semiconductors.
- Fluent in English, Russian & Armenian.
- Lived in 🇺🇸🇬🇧🇷🇺🇦🇲 & 🇲🇽🇵🇦🇦🇷🇩🇪🇦🇪🇹🇭🇲🇾🇻🇳🇮🇩.
- Frequent host of "Systems" meetups in [Armenia](https://github.com/cpp-armenia/meetings), and beyond.

For ~20 years, I've been coding in C++, CUDA, and Python — optimizing Assembly on x86 & ARM.
Prefer spaces over tabs, and use east-const and procedural code over OOP or functional abstractions.

__Want to chat?__
I'm __`@ashvardanian`__ on [GitHub](https://github.com/ashvardanian), [LinkedIn](https://linkedin.com/in/ashvardanian), [Twitter](https://twitter.com/ashvardanian), [Facebook](https://fb.com/ashvardanian), and [YouTube](https://youtube.com/playlist?list=PL2kcrNAeGTFzZbccNB3P_xruYPskMmwRT).
For venture, reach me at ash@aal.vc 🤗

[![GitHub User's stars: AshVardanian](https://img.shields.io/github/stars/ashvardanian?style=social&label=Personal%20Stars)](https://github.com/ashvardanian)
[![GitHub Org's stars: Unum-Cloud](https://img.shields.io/github/stars/unum-cloud?style=social&label=Unum%20Cloud%20Stars)](https://github.com/unum-cloud)
[![GitHub Org's stars: Unum-Science](https://img.shields.io/github/stars/unum-science?style=social&label=Unum%20Science%20Stars)](https://github.com/unum-science)
[![HackerNews User Karma](https://img.shields.io/hackernews/user-karma/ashvardanian?label=HackerNews)](https://ashvardanian.com/about#hackernews) <br/>
[![USearch Python installs](https://static.pepy.tech/personalized-badge/usearch?period=total&units=abbreviation&left_color=black&right_color=blue&left_text=USearch%20Python%20installs)](https://github.com/unum-cloud/USearch)
[![StringZilla Python installs](https://static.pepy.tech/personalized-badge/stringzilla?period=total&units=abbreviation&left_color=black&right_color=blue&left_text=StringZilla%20Python%20installs)](https://github.com/ashvardanian/StringZilla)
[![SimSIMD Python installs](https://static.pepy.tech/personalized-badge/simsimd?period=total&units=abbreviation&left_color=black&right_color=blue&left_text=SimSIMD%20Python%20installs)](https://github.com/ashvardanian/SimSIMD)
[![NumKong Python installs](https://static.pepy.tech/personalized-badge/numkong?period=total&units=abbreviation&left_color=black&right_color=blue&left_text=NumKong%20Python%20installs)](https://github.com/ashvardanian/NumKong)

## Repositories

__Four Engines, One C ABI__

- __[USearch](https://github.com/unum-cloud/USearch)__ - one proximity graph for vector search, sparse products & attention, across RAM, VRAM & NVMe, over dense vectors, sequences, 3D shapes & geospatial sets.
  The search engine inside ClickHouse, DuckDB, YugabyteDB, TiDB, ScyllaDB & other databases.
- __[UStore](https://github.com/unum-cloud/UStore)__ - an embedded transactional database for blobs, documents & graphs that commit together with USearch, with kernel-bypass NVMe through io_uring & SPDK and GPU-accelerated compaction.
- __[UCall](https://github.com/unum-cloud/UCall)__ - a low-latency client-server engine built around Noise, io_uring & SIMD, with synchronous handlers and server-side batching, from C and C++ to Python, Rust, Go & Mojo.
- __[UForm](https://github.com/unum-cloud/UForm)__ - distributed training & inference for multimodal perception: one byte-level encoder for text, images, video & audio, trained without a tokenizer, codec or PyTorch.

__Four Libraries Beneath Them__

- __[NumKong](https://github.com/ashvardanian/NumKong)__ - the successor to SimSIMD: mixed-precision math, linear algebra & retrieval kernels from 4-bit integers to 128-bit complex numbers, for x86, Arm, RISC-V, LoongArch, Power & WebAssembly.
- __[StringZilla](https://github.com/ashvardanian/StringZilla)__ - SIMD, SWAR & GPU kernels for strings: search, hashing, sorting, edit distances, UTF-8 segmentation & ciphers, with a [CLI](https://github.com/ashvardanian/StringZilla-CLI) on top.
- __[ForkUnion](https://github.com/ashvardanian/ForkUnion)__ - a NUMA-aware fork-join thread pool with no allocations, syscalls, CAS loops or false sharing on the hot path, for C++, C, Rust, Zig & Mojo.
- __[SmashTable](https://github.com/ashvardanian/SmashTable)__ - transactions across containers: one update spans several maps, sets & indexes, GPU-capable atomic hash tables included.

They ship inside open-source databases like [ClickHouse](https://github.com/ClickHouse/ClickHouse), [DuckDB](https://github.com/duckdb/duckdb), [YugabyteDB](https://github.com/yugabyte/yugabyte-db), [TiDB](https://github.com/pingcap/tidb), [ScyllaDB](https://github.com/scylladb/scylladb), [MatrixOne](https://github.com/matrixorigin/matrixone), [Datalevin](https://github.com/datalevin/datalevin), [DragonflyDB](https://github.com/dragonflydb/dragonfly), [Memgraph](https://github.com/memgraph), [Vald](https://github.com/vdaas/vald), [Turso](https://github.com/tursodatabase/turso) & [Chroma](https://github.com/chroma-core/chroma), LLM toolchains like [LangChain](https://github.com/langchain-ai/langchain), [LlamaIndex](https://github.com/run-llama/semtools), [Microsoft Semantic Kernel](https://github.com/microsoft/semantic-kernel), [Nomic GPT4All](https://github.com/nomic-ai/gpt4all) & [Surf](https://github.com/deta/surf), and many less "open" systems: the backends of major AI labs, government intelligence agencies, hyperscale clouds, Fortune 500 companies, and iOS & Android apps with hundreds of millions of users.

__Open Formats & Datasets__

- [SafeGraphs](https://github.com/safegraphs/SafeGraphs) - the SafeTensors of graphs: one memory-mappable format to exchange search indexes between CPUs, GPUs & machines
- [USearchMolecules](https://github.com/unum-science/USearchMolecules) - an open, searchable atlas of small molecules, proteins & antibodies, with fingerprints, sequences & 3D shapes, free on AWS
- [SpaceV](https://github.com/ashvardanian/SpaceV) - 1 billion vectors from Microsoft SpaceV, extended for usability

__Science on GPUs__

- [AffineGaps](https://github.com/unum-science/AffineGaps) - exact biosequence alignment & folding on GPUs, with traceback
- [SmallField](https://github.com/unum-science/SmallField) - small-molecule 3D conformers from SMILES, one CUDA warp per molecule
- [ScalingElections](https://github.com/ashvardanian/ScalingElections) - Condorcet voting at GPU speed in CUDA & Mojo
- [ScalingContrasts](https://github.com/ashvardanian/ScalingContrasts) - NVLink & RDMA primitives for scaled-up contrastive learning

__Benchmarks Against the Alternatives__

- [RetriEval](https://github.com/ashvardanian/RetriEval) - vector search engines head to head on billion-scale datasets, from USearch, FAISS & cuVS to Qdrant, Weaviate, LanceDB & Redis
- [CrudEval](https://github.com/ashvardanian/CrudEval) - create, read, update & delete at hardware speeds, the Rust successor to UCSB & YCSB
- [TablEval](https://github.com/ashvardanian/TablEval) - analytics over billions of rows, from DuckDB, DataFusion & Polars to ClickHouse, PostgreSQL & cuDF
- [ServEval](https://github.com/ashvardanian/ServEval) - serving at agentic scale: UCall against axum, actix-web, tonic, FastAPI, Ray Serve & gRPC
- [NumWars](https://github.com/ashvardanian/NumWars) - NumKong against the best Rust & Python BLAS libraries
- [StringWars](https://github.com/ashvardanian/StringWars) - StringZilla against the best Rust & Python string libraries, on CPUs & GPUs
- [HashEvals](https://github.com/ashvardanian/HashEvals) - avalanche & differential tests for string hash functions
- [ParallelReductionsBenchmark](https://github.com/ashvardanian/ParallelReductionsBenchmark) - summing numbers fast in CUDA, OpenCL, Metal, OpenMP, TBB, AVX-512 & Rust

__Tutorials & Small Tools__

- [less_slow.cpp](https://github.com/ashvardanian/less_slow.cpp) - a performance-oriented mindset for C++, CUDA, PTX & assembly, also in [Rust](https://github.com/ashvardanian/less_slow.rs) & [Python](https://github.com/ashvardanian/less_slow.py)
- [FatWheels](https://github.com/ashvardanian/FatWheels) - a starter kit for fat Python wheels: CPU kernels multi-versioned for AVX2, SVE & RVV, plus CUDA & ROCm, from one source
- [FasterFASTA](https://github.com/unum-science/FasterFASTA) - a CLI to parse, sort, deduplicate & transliterate FASTA & FASTQ files
- [StringTape](https://github.com/ashvardanian/StringTape) - Arrow-compatible tapes for space-efficient string arrays in Rust
- [JsonTape](https://github.com/ashvardanian/JsonTape) - an allocator-aware JSON & JSON5 parser in Rust
- [LibSee](https://github.com/ashvardanian/LibSee) - profiling LibC calls with `LD_PRELOAD` tricks
- [JaccardIndex](https://github.com/ashvardanian/JaccardIndex) - bit-level Jaccard & population counts with Harley-Seal adders & lookups
- [SwiftSemanticSearch](https://github.com/ashvardanian/SwiftSemanticSearch) - on-device text-to-image search with USearch & UForm on iOS
- [NetworkXternal](https://github.com/ashvardanian/NetworkXternal) - NetworkX-like Python over Postgres, SQLite, MongoDB & Neo4J

## Materials

- [Tech Talks](https://ashvardanian.com/talks)
- [Personal Blog](https://ashvardanian.com/archives)
- [Corporate Blog](https://www.unum.cloud/blog)

Cherry picks:
[![](https://img.shields.io/youtube/views/bDRo7Cf7x1o?label=Matrix%20Multiplication%20Assembly%20Instructions%2C%202025)](https://www.youtube.com/watch?v=bDRo7Cf7x1o&list=PL2kcrNAeGTFzZbccNB3P_xruYPskMmwRT)
[![](https://img.shields.io/youtube/views/ybWeUf_hC7o?label=Designing%20the%20fastest%20ACID%20Key-Value%20Store%2C%202022)](https://www.youtube.com/watch?v=ybWeUf_hC7o&list=PL2kcrNAeGTFzZbccNB3P_xruYPskMmwRT)
[![](https://img.shields.io/youtube/views/AA4RI6o0h1U?label=Dive%20into%20the%20general%20purpose%20GPU%20programming%2C%202019)](https://www.youtube.com/watch?v=AA4RI6o0h1U&list=PL2kcrNAeGTFzZbccNB3P_xruYPskMmwRT)
[![](https://img.shields.io/youtube/views/PQKYc0zK0iU?label=Bird's%20Eye%20View%20of%20Open-Source%20AI%20Infrastructure%2C%202023)](https://www.youtube.com/watch?v=PQKYc0zK0iU&list=PL2kcrNAeGTFzZbccNB3P_xruYPskMmwRT&t=65s)
[![](https://img.shields.io/youtube/views/UMrhB3icP9w?label=Vector%20Search%20and%20Databases%20at%20Scale%2C%202023)](https://www.youtube.com/watch?v=UMrhB3icP9w&list=PL2kcrNAeGTFzZbccNB3P_xruYPskMmwRT&t=65s)
[![](https://img.shields.io/youtube/views/L9ELuU3GeNc?label=Fantastic%20Data%20Science%20Libraries%20and%20Where%20to%20Find%20Them%2C%202023)](https://www.youtube.com/watch?v=L9ELuU3GeNc&list=PL2kcrNAeGTFzZbccNB3P_xruYPskMmwRT)

