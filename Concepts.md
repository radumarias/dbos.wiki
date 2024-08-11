We want to create a kernel that takes advantages of the the technologies and benefit of the new hardware enchantments like:
- [SIMD](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data) single instruction/multiple data
    - [simd](https://doc.rust-lang.org/std/simd/index.html)
    - [rdma](https://crates.io/crates/rdma)
- [Zero-copy from disk](https://en.wikipedia.org/wiki/Zero-copy)
    crates:
    - [zerocopy](https://docs.rs/zerocopy/latest/zerocopy)
- [RDMA](https://en.wikipedia.org/wiki/Remote_direct_memory_access) remote direct memory access
    crates:
    - [rdma](https://crates.io/crates/rdma)
    - [async-rdma](https://crates.io/crates/async-rdma)
    - [rdma-core-sys](https://crates.io/crates/rdma-core-sys)
- QUIC network layer
    crates:
    - [quinn](https://crates.io/crates/quinn)
    - [h3-quinn](https://crates.io/crates/h3-quinn)
    - [iroh-quinn](https://crates.io/crates/iroh-quinn)
- Very performant relational `SQL` distributed database similar to [sqlite](https://www.sqlite.org) or [tidb](https://github.com/pingcap/tidb)
- NoSQL distributed `ACID` database similar to [MongoDB](https://www.mongodb.com), [zetta](https://github.com/zhihu/zetta) or [tidis](https://github.com/yongman/tidis)
- Distributed filesystem
    - communication with QUIC
    - sync with `Mainline DHT` and `BitTorrent`
    - encryption using [rencfs](https://github.com/radumarias/rencfs)
    - [deduplication](https://en.wikipedia.org/wiki/Data_deduplication)
    - [compression](https://en.wikipedia.org/wiki/Data_compression) using [LZ4](https://en.wikipedia.org/wiki/LZ4_(compression_algorithm))