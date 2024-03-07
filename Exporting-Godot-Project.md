## Overview

Exporting from Godot may require the following additional steps. See the export configuration of the [example Godot project](https://github.com/ashtonmeuser/godot-wasm/tree/master/examples) for a practical illustration.

1. For macOS exports, disable library validation in Project → Export → Options.
1. If your project contains Wasm files, they'll need to be marked for export. Add `*.wasm` in Project → Export → Resources.

## Explanation

Library validation must be disabled for macOS users as the compiled Godot Wasm addon dynamic library is not signed by the same Apple Developer ID as the main Godot executable. This may not be required if Godot was manually built including Godot Wasm as a Godot module (see [Installation](https://github.com/ashtonmeuser/godot-wasm/wiki/Getting-Started#godot-module)).

Godot does recognize Wasm module binaries in the project directory as Godot resources to be included in the exported project. Thus, we'll need to inform Godot that these are to packaged.