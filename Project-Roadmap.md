## High-Level Goals

Please feel free submit a PR or an [issue](https://github.com/ashtonmeuser/godot-wasm/issues).

- [x] Load module
- [x] Export functions
- [x] Export global constants
- [x] Export global mutables
- [x] Export memories
- [x] Import functions
- [x] Map export names to indices (access function/global by name)
- [x] Inspect module exports
- [x] ~~Automatically provide [AssemblyScript special imports](https://www.assemblyscript.org/concepts.html#special-imports)~~ Deferring language all language-specific implementation in favour of WASI
- [x] Inspect function signatures
- [x] WASI permissions model
- [x] WASI clock and random support
- [x] WASI CLI argument support
- [x] ~~WASI environment variable support~~ Stubbed out (emulate empty env)
- [x] External memory
- [x] Automatically cast to 32-bit values
- [ ] Set export globals
- [ ] Import globals
- [ ] Export tables
- [ ] WASI filesystem support
- [ ] Module timeout (fuel and/or epoch based)