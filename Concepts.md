We want to create a kernel that takes advantages of the the technologies and benefit of the new hardware enchantments like:
- [SIMD](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data)    
    crates:
    - [simd](https://doc.rust-lang.org/std/simd/index.html)
    - [rdma](https://crates.io/crates/rdma)
- [Zero-copy from disk](https://en.wikipedia.org/wiki/Zero-copy)    
    crates:
    - [zerocopy](https://docs.rs/zerocopy/latest/zerocopy)
- [RDMA](https://en.wikipedia.org/wiki/Remote_direct_memory_access)    
    crates:
    - [rdma](https://crates.io/crates/rdma)
    - [async-rdma](https://crates.io/crates/async-rdma)
    - [rdma-core-sys](https://crates.io/crates/rdma-core-sys)