## Overview

[WASI](https://wasi.dev/) is a common system interface for WebAssembly. Many languages and frameworks targeting Wasm take advantage of or rely on WASI. To support these, Godot Wasm supports a small subset of common WASI import functions by default. This enables easier use of WASI-reliant Wasm modules without reimplementing common functionality.

Information regarding specific WASI import functions can be found in the WASI specification.

## Supported Import Functions
- [`wasi_snapshot_preview1.fd_write`](https://github.com/WebAssembly/WASI/blob/main/legacy/preview1/docs.md#-fd_writefd-fd-iovs-ciovec_array---resultsize-errno)
- [`wasi_snapshot_preview1.proc_exit`](https://github.com/WebAssembly/WASI/blob/main/legacy/preview1/docs.md#-proc_exitrval-exitcode)
- [`wasi_snapshot_preview1.clock_time_get`](https://github.com/WebAssembly/WASI/blob/main/legacy/preview1/docs.md#-clock_time_getid-clockid-precision-timestamp---resulttimestamp-errno)
- [`wasi_snapshot_preview1.args_sizes_get`](https://github.com/WebAssembly/WASI/blob/main/legacy/preview1/docs.md#-args_sizes_get---resultsize-size-errno)
- [`wasi_snapshot_preview1.args_get`](https://github.com/WebAssembly/WASI/blob/main/legacy/preview1/docs.md#-args_getargv-pointerpointeru8-argv_buf-pointeru8---result-errno)
- [`wasi_snapshot_preview1.environ_sizes_get`](https://github.com/WebAssembly/WASI/blob/main/legacy/preview1/docs.md#-environ_sizes_get---resultsize-size-errno) (stubbed out)
- [`wasi_snapshot_preview1.environ_get`](https://github.com/WebAssembly/WASI/blob/main/legacy/preview1/docs.md#-environ_getenviron-pointerpointeru8-environ_buf-pointeru8---result-errno) (stubbed out)
- [`wasi_snapshot_preview1.random_get`](https://github.com/WebAssembly/WASI/blob/main/legacy/preview1/docs.md#-random_getbuf-pointeru8-buf_len-size---result-errno)

Note that some functions are stubbed out to ensure a safer Wasm sandbox while maintaining compatibility. For example, Wasm modules are intentionally unable to access environment variables using `wasi_snapshot_preview1.environ_sizes_get` which simply reports no accessible environment variables.

## Extensions Model

The above WASI import functions are enabled by default via the `wasi_preview1` extension. This can be disabled by removing `wasi_preview1` from the [`Wasm.extensions`](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#packedstringarray-extensions) array. More extensions may be made available for configuration in the future e.g. WASI Preview 2.