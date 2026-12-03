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

__Four Single-Node "Engines"__ for IO-bound workloads:

- __[USearch](https://github.com/unum-cloud/USearch)__ uses one proximity graph for search, sparse products, and attention over dense vectors, sequences, 3D shapes, and geospatial sets across RAM, VRAM, and NVMe.
- __[UStore](https://github.com/unum-cloud/UStore)__ is an embedded database that commits blobs, documents, graphs, and USearch index updates in the same transaction, with kernel-bypass NVMe I/O and GPU-accelerated compaction.
- __[UCall](https://github.com/unum-cloud/UCall)__ keeps HTTP handlers synchronous while `io_uring` overlaps network I/O, with Noise for secure transport, SIMD for parsing, and server-side batching for GPU inference and database queries.
- __[UForm](https://github.com/unum-cloud/UForm)__ uses custom CUDA kernels to train and serve a shared byte-level encoder for text, images, video, and audio across GPUs without depending on PyTorch.

__Four Primitives "Libraries"__ with goofy names, providing the low-level kernels for the higher-level projects above:

- __[NumKong](https://github.com/ashvardanian/NumKong)__ 🦍, formerly SimSIMD, provides kernels for mixed-precision math, linear algebra, and retrieval, covering types from 4-bit integers to 128-bit complex numbers on CPUs and in WebAssembly.
- __[StringZilla](https://github.com/ashvardanian/StringZilla)__ 🦖 accelerates exact and fuzzy search, hashing, sorting, edit distance, and UTF-8 segmentation with SIMD, SWAR, and GPU kernels, with shell commands in [StringZilla-CLI](https://github.com/ashvardanian/StringZilla-CLI).
- __[ForkUnion](https://github.com/ashvardanian/ForkUnion)__ 🍴 is a NUMA-aware fork-join pool for tight parallel loops in C++, C, Rust, Zig, and Mojo that dispatches work without heap allocations, syscalls, CAS loops, or false sharing.
- __[SmashTable](https://github.com/ashvardanian/SmashTable)__ 💥 lets C++ and Python programs commit a single update across maps, sets, and indexes by checking that every container can commit before any of them writes.

Some of those eight projects above - ship in open-source databases like [ClickHouse](https://github.com/ClickHouse/ClickHouse), [DuckDB](https://github.com/duckdb/duckdb), [YugabyteDB](https://github.com/yugabyte/yugabyte-db), [TiDB](https://github.com/pingcap/tidb), [ScyllaDB](https://github.com/scylladb/scylladb), [MatrixOne](https://github.com/matrixorigin/matrixone), [Datalevin](https://github.com/datalevin/datalevin), [DragonflyDB](https://github.com/dragonflydb/dragonfly), [Memgraph](https://github.com/memgraph), [Vald](https://github.com/vdaas/vald), [Turso](https://github.com/tursodatabase/turso) & [Chroma](https://github.com/chroma-core/chroma), LLM toolchains like [LangChain](https://github.com/langchain-ai/langchain), [LlamaIndex](https://github.com/run-llama/semtools), [Microsoft Semantic Kernel](https://github.com/microsoft/semantic-kernel), [Nomic GPT4All](https://github.com/nomic-ai/gpt4all) & [Surf](https://github.com/deta/surf), and many less "open" systems: the backends of major AI labs, government intelligence agencies, hyperscale clouds, Fortune 500 companies, and iOS & Android apps with hundreds of millions of users.

__Other Projects__ include datasets, benchmarks, tutorials, and GPU-accelerated tools for life sciences:

- [SafeGraphs](https://github.com/safegraphs/SafeGraphs) stores graph indexes in a memory-mappable format for exchange across devices.
- [USearchMolecules](https://github.com/unum-science/USearchMolecules) is an open atlas of molecules, proteins, and antibodies for similarity search.
- [AffineGaps](https://github.com/unum-science/AffineGaps) runs exact sequence alignment and RNA folding on GPUs, including traceback.
- [SmallField](https://github.com/unum-science/SmallField) generates 3D conformers from SMILES, one CUDA warp per molecule.
- [ScalingElections](https://github.com/ashvardanian/ScalingElections) parallelizes Condorcet voting methods in CUDA and Mojo.
- [ScalingContrasts](https://github.com/ashvardanian/ScalingContrasts) provides NVLink and RDMA primitives for distributed contrastive training.
- [RetriEval](https://github.com/ashvardanian/RetriEval) benchmarks billion-scale vector search against exact ground truth.
- [CrudEval](https://github.com/ashvardanian/CrudEval) compares CRUD performance across key-value, document, and graph stores.
- [TablEval](https://github.com/ashvardanian/TablEval) benchmarks analytics engines on the same Parquet datasets.
- [ServEval](https://github.com/ashvardanian/ServEval) benchmarks serving frameworks from loopback to multi-NIC traffic.
- [NumWars](https://github.com/ashvardanian/NumWars) compares mixed-precision numerical libraries in Rust and Python.
- [StringWars](https://github.com/ashvardanian/StringWars) benchmarks CPU and GPU text processing in Rust and Python.
- [HashEvals](https://github.com/ashvardanian/HashEvals) tests hash functions for avalanche, collisions, and distribution skew.
- [ParallelReductionsBenchmark](https://github.com/ashvardanian/ParallelReductionsBenchmark) compares CPU and GPU reductions across languages.
- [Less Slow](https://github.com/ashvardanian/less_slow.cpp) measures what abstractions cost in C++, [Rust](https://github.com/ashvardanian/less_slow.rs), and [Python](https://github.com/ashvardanian/less_slow.py).
- [FatWheels](https://github.com/ashvardanian/FatWheels) shows how to package multiple SIMD generations and GPU backends together.
- [FasterFASTA](https://github.com/unum-science/FasterFASTA) processes compressed FASTA and FASTQ in parallel with SIMD.
- [StringTape](https://github.com/ashvardanian/StringTape) packs strings into contiguous tapes or indexes them in shared buffers.
- [JsonTape](https://github.com/ashvardanian/JsonTape) parses JSON and JSON5 in Rust using caller-chosen allocators.
- [LibSee](https://github.com/ashvardanian/LibSee) profiles and fuzzes libc calls through `LD_PRELOAD`.
- [JaccardIndex](https://github.com/ashvardanian/JaccardIndex) benchmarks Jaccard similarity and population counts on packed bits.
- [SwiftSemanticSearch](https://github.com/ashvardanian/SwiftSemanticSearch) searches live camera frames on-device by text or image.
- [NetworkXternal](https://github.com/ashvardanian/NetworkXternal) lets NetworkX-style graphs outgrow RAM by storing them in databases.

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

