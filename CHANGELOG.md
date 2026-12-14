### 0.5.3 ###
* :star: The small read and write routines are now marked `#[inline]`, so other crates can inline them without LTO. Before, most typed reads and writes were a function call from another crate, so the compiler couldn't fold them into the caller's code. In dnp3 this cut about 11.6% of the instructions per integrity poll and 7.9% per event poll (callgrind, default release profile). See [#22](https://github.com/stepfunc/scursor/issues/22).

### 0.5.2 ###
* :star: Added 24-bit unsigned read and write routines (`read_u24_le`, `read_u24_be`, `write_u24_le`, `write_u24_be`), which read into and write from the low 3 bytes of a `u32`. See [#20](https://github.com/stepfunc/scursor/pull/20).

### 0.5.1 ###
* :bug: `ReadCursor::transaction` closures can now return data borrowed from the input. See [#12](https://github.com/stepfunc/scursor/issues/12).
* :bug: `WriteCursor::at_pos` now accepts `FnOnce` closures. See [#13](https://github.com/stepfunc/scursor/issues/13).
* :bug: `ReadCursor::transaction` now restores the whole cursor on error, not just its position. See [#16](https://github.com/stepfunc/scursor/issues/16).
* :book: Documented that write transactions restore only the position, not buffer contents. Corrected the `TrailingBytes::count` and `WriteCursor::written_since` docs.
* :wrench: Replaced the Kani proofs with link-time `no_panic` checks, run in CI, covering every public routine for all inputs. A test fails if a new routine is left out of the check. A canary test confirms the check still detects panics.
* :wrench: Added round-trip property tests and a CI workflow.
* Declared the minimum supported Rust version (1.77).

### 0.5.0 ###
* :star: Optimized all integer and floating point read operations using the stabilized `slice::first_chunk` (Rust 1.77+).
* :star: Added missing symmetric big-endian read/write routines for `u32`, `i32`, `f32`, `f64`, and `u48`.
* :star: Integrated formal verification using Kani to mathematically prove panic-freedom.
* Strictly enforced clippy lints for `panic`, `unwrap`, `expect`, and `indexing_slicing`.
* Updated documentation and CI badges.

### 0.4.0 ###
* :star: Add `read_array` method for const-generic fixed-size arrays.
* :star: Add u64/i64 write methods (little-endian and big-endian).

### 0.3.0 ###
* :star: Add u128/i128 read and write support (little-endian and big-endian).
* Document panic-free design in README.
* Use `into()` instead of `as` for widening conversions.

### 0.2.0 ###
* Specify lints in Cargo.toml instead of lib.rs.
* :star: Add method to `ReadCursor` to retrieve the position.
* :star: Argument to read/write transaction are now `FnOnce` per [#1](https://github.com/stepfunc/scursor/issues/1).