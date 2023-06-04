## High-Level Goals

Please feel free submit a PR or an [issue](https://github.com/ashtonmeuser/godot-wasm/issues).

- [x] Load module
- [x] Export functions
- [x] Export global constants
- [x] Export global mutables
- [ ] Export tables
- [x] Export memories
- [x] Import functions
- [ ] Import globals
- [x] Map export names to indices (access function/global by name)
- [x] Inspect module exports
- [x] ~~Automatically provide [AssemblyScript special imports](https://www.assemblyscript.org/concepts.html#special-imports)~~ Deferring language all language-specific implementation in favour of WASI
- [ ] Automatically cast to 32-bit values
- [x] Inspect function signatures
- [ ] Set export globals
- [x] WASI permissions model
- [x] WASI clock and random support
- [ ] WASI filesystem support
- [ ] ~~WASI environment variable support~~ Stubbed out (emulate empty env)
- [x] WASI CLI argument support