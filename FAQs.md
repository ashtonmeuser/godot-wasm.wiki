## Why Would I Use Wasm in Godot?

There are many reasons why you'd want the ability to run Wasm in Godot and interact with it via GDScript!

- **Use (almost) any language!** You can create a WebAssembly module from any compatible language e.g. Rust, Go, AssemblyScript. This provides the ability to use existing libraries for these languages.
- **Safe & sandboxed.** Securely run untrusted mods and extensions. Because WebAssembly is sandboxed, you can run Wasm modules from untrusted sources without risking your users' safety. This opens the door for zero-trust mods and plugins for your Godot project.
- **Compile once, run everywhere.** Wasm is a portable binary format meaning there's no need to compile binaries for Windows x86, Windows x64, macOS ARM, macOS x86, Linux, etc. separately.
- **Raw speed!** WebAssembly runs incredibly fast. This is particularly apparent when compared to Godot's high-level GDScript. Compute-heavy operations may be ideal tasks to hand off to Wasm. See [Benchmarks](Benchmarks) for a comparison.

## What is Godot Wasm?

Godot Wasm embeds a WebAssembly (Wasm) runtime in your Godot project. It allows you to interact with Wasm modules from GDScript. This is a powerful paradigm that allows developers to enhance their Godot projects with fast, secure, single-binary-multi-platform extensions.

## What is WebAssembly?

[WebAssembly](https://webassembly.org/) (Wasm) is a binary format that runs in a sandboxed virtual machine. It provides a portable target for many programming languages. That means that you can compile a Wasm module once from a language of your choice e.g. Rust, Go, C++ and run it on any platform!

Additionally, WebAssembly's sandboxed model means that you can run untrusted binaries without fear that they can corrupt your machine or access files which they shouldn't!

## What is WASI?

[WASI](https://wasi.dev/) (WebAssembly System Interface) provides a POSIX-like interface definition that allows WebAssembly modules to interact with the machine on which they're being run (the host). Without WASI, WebAssembly modules have no way to access simple host features available outside of the Wasm VM like printing to to STDOUT, file access, cryptographicly-secure random number generation, system clock time, etc.

Godot Wasm implements a basic subset of these interfaces to extend the abilities of Wasm modules running in Godot. However, to promote security, not all interfaces are provided by Godot Wasm by default. If you need to support a new WASI behaviour, you're free to do so via the imports you provide to a Wasm module when instantiating via Godot Wasm's `Wasm.instantiate()` method. The default behaviours for default WASI functions may also be overridden by explicitly providing the relevant import.

## Can It Run Doom?
<p align="center">
<img width="688" alt="Doom Running in Godot via Godot Wasm" src="https://github.com/ashtonmeuser/godot-wasm/assets/7253863/15082050-c32f-42d3-9cdb-ddd361406159">
</p>
<p align="center">
<a href="https://github.com/ashtonmeuser/godot-wasm-doom">Yes, it can</a>.
</p>

## How Do I Build a Wasm Module?

There are many ways in which to build a Wasm module and many programming languages from which to compile. See [Awesome Wasm Langs](https://github.com/appcypher/awesome-wasm-langs) for an idea of the breadth of Wasm support.

Mozilla provides a [great guide](https://hacks.mozilla.org/2017/02/creating-and-working-with-webassembly-modules/) on getting started building Wasm modules. For some concrete examples of building a module from a variety of languages, see [here](https://github.com/ashtonmeuser/wasm-languages).

## How Do I Export My Project?

Godot Wasm can be exported to Windows, macOS, and Linux.

Once Godot Wasm has been installed, you can export your Godot project as you typically might. For macOS exports, you'll have to disable library validation in Project → Export → Options. Finally, if you're including Wasm binaries in your project, you'll need to mark these for inclusion in your export by adding `*.wasm` in Project → Export → Resources.

If you're building Godot Wasm as a Godot module, ensure you're using the export template that you compiled yourself following the [official guides](https://docs.godotengine.org/en/stable/contributing/development/compiling/index.html).

## What Runtime Does Godot Wasm Use?

By default, Godot Wasm uses [Wasmer](https://wasmer.io/) as the underlying WebAssembly runtime. Optionally, [Wasmtime](https://wasmtime.dev/) can be used as the runtime (see [Runtime Options documentation](https://github.com/bytecodealliance/wasm-micro-runtime)). Godot Wasm interfaces with the runtime via the [Wasm C API](https://github.com/WebAssembly/wasm-c-api) meaning that swapping out the runtime for another that supports this API e.g. [Wasm Micro Runtime](https://github.com/bytecodealliance/wasm-micro-runtime) is theoretically possible, although untested.

## Why Doesn't Godot Wasm Support Web Exports?

Currently, Wasmer, the runtime used by Godot Wasm, is not able to be exported to run in the web. There are issues tracking support for HTML5/web exports. See [#15](https://github.com/ashtonmeuser/godot-wasm/issues/15) and [#18](https://github.com/ashtonmeuser/godot-wasm/issues/18).