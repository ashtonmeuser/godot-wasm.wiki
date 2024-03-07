## Build Godot Wasm

These instructions describe the process of building the Godot Wasm GDExtension/GDNative addon. For building the Godot engine with Godot Wasm as a module, see [Installation](https://github.com/ashtonmeuser/godot-wasm/wiki/Getting-Started#godot-module).

This is intended to aid in developing the Godot Wasm project; not simply using it in a Godot project.

These instructions are tailored to UNIX machines.

1. Clone repo and submodules via `git clone --recurse-submodules https://github.com/ashtonmeuser/godot-wasm.git`.
1. Ensure the correct Godot submodule commit is checked out. Refer to relevant branch of the [godot-cpp project](https://github.com/godotengine/godot-cpp/tree/3.x) e.g. `3.x` to verify submodule hash. At the time of this writing, the hash for the godot-cpp submodule was `1049927a596402cd2e8215cd6624868929f5f18d`.
1. Install [SConstruct](https://scons.org/) via `pip install SCons`. SConstruct is what Godot uses to build Godot and generate C++ bindings. For convenience, we'll use the same tool to build the Godot TF Inference addon.
1. Compile the Godot C++ bindings. From within the *godot-cpp* directory, run `scons target=template_release generate_bindings=yes platform=PLATFORM` replacing `PLATFORM` with your relevant platform type e.g. `macos`, `linux`, `windows`, etc.
1. Compile the Godot Wasm addon. From the repository root directory, run `scons target=template_release platform=PLATFORM` once again replacing `PLATFORM` with your platform. This will create the *addons/godot-wasm/bin/PLATFORM* directory where `PLATFORM` is your platform. You should see a dynamic library (*.dylib*, *.so*, *.dll*, etc.) created within this directory. Note that this step will automatically download Wasmer libraries from the [Wasmer releases](https://github.com/wasmerio/wasmer/releases) page if a *wasmer* directory is not found. If you'd prefer to do this manually, download the Wasmer artifact and extract it to into a *wasmer* directory at the root of the Godot Wasm project. Verify that the *wasmer* directory contains *include* and *lib* subdirectories. This step can optionally include the arguments `download_runtime=yes` and `runtime_version=vX.Y.Z` (replacing `X`, `Y`, `Z` with major, minor, patch versions) to force a (re)download of Wasmer and override the default Wasmer download version, respectively.
1. Compress the addons directory via `zip -FSr addons.zip addons`. This allows the addon to be conveniently distributed and imported into Godot. This ZIP file can be imported directly into Godot (see [Installation](https://github.com/ashtonmeuser/godot-wasm#installation)).

> **Note**
> When building for Godot 3.x, use `target=release` instead of `target=template_release` in the instructions above. Additionally, use `platform=osx` instead of `platform=macos` when building for macOS.

If frequently iterating on the addon using a Godot project, it may help to create a symlink from the Godot project to the compiled addon via `ln -s RELATIVE_PATH_TO_ADDONS addons` from the root directory of your Godot project.

## Changing Runtime

Godot Wasm supports both the [Wasmer](https://wasmer.io/) and [Wasmtime](https://wasmtime.dev/) runtimes. By default, Wasmer is used. To build with a different runtime, supply `wasm_runtime=RUNTIME` (replacing `RUNTIME` with `wasmer` or `wasmtime`) when building the addon.