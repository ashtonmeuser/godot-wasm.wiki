<p align="center">
  <img width="200" src="https://github.com/ashtonmeuser/godot-wasm/assets/7253863/201300b3-41bc-4c54-b649-01d325ff8b69" alt="Godot Wasm Logo">
</p>
<p align="center">
  <a href="https://github.com/ashtonmeuser/godot-wasm/actions/workflows/addon.yml"><img src="https://github.com/ashtonmeuser/godot-wasm/actions/workflows/addon.yml/badge.svg" alt="Addon Status"></a>
  <a href="https://github.com/ashtonmeuser/godot-wasm/blob/master/LICENSE"><img src="https://img.shields.io/github/license/ashtonmeuser/godot-wasm" alt="License"></a>
  <a href="https://github.com/ashtonmeuser/godot-wasm/releases/latest"><img src="https://img.shields.io/github/v/release/ashtonmeuser/godot-wasm" alt="Version"></a>
  <a href="https://github.com/ashtonmeuser/godot-wasm/wiki"><img src="https://img.shields.io/badge/Wiki-000000?logo=github" alt="Wiki"></a>
</p>

## Table of Contents
1. [Getting Started](Getting-Started)
1. [FAQs](FAQs)
1. [Examples](Examples)
1. [Imports & Exports](Imports-&-Exports)
1. [Memory Operations](Memory-Operations)
1. [WASI Support](WASI)
1. [Benchmarks](Benchmarks)
1. [Class Documentation](Class-Documentation)
1. [Development](Development)
1. [Exporting Godot Project](Exporting-Godot-Project)
1. [Project Roadmap](Project-Roadmap)

## About Godot Wasm

Godot Wasm provides a [WebAssembly](https://webassembly.org/) (often referred to as Wasm) runtime embedded in Godot. Wasm modules are extremely fast, safe & sandboxed, and compilable from a wide variety of programming languages! For more information on WebAssembly and its potential uses in relation to a game engine, see [Frequently Asked Questions](FAQs). Using Godot Wasm, you can interact with Wasm modules from GDScript.

Godot Wasm also includes a basic subset of [WASI](https://wasi.dev/) bindings to provide conveniences like printing, cryptographically-secure random number generation, access to system clock, etc.

## Compatibility

Godot Wasm runs in any Godot context you'd like! That includes Godot 4.x GDExtension addon, Godot 4.x module, Godot 3.x GDNative, or Godot 3.x module. For more information on the different installation methods, see [Getting Started](Getting-Started) and [FAQs](FAQs).

Projects built with Godot Wasm are exportable to Windows, macOS, and Linux.

## Features

Godot Wasm supports a rich feature set of Wasm capabilities.

- Compile Wasm module from bytecode
- Inspect module imports & exports
- Instantiate Wasm module
- Provide GDScript methods as module import functions
- Invoke Wasm export functions
- Access Wasm export globals
- Raw access to Wasm module exported memory
- Limit WASI system access via permissions

For more Godot Wasm features on the horizon, see the [Project Roadmap](Project-Roadmap).
