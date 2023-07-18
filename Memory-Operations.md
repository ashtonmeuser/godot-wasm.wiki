## Overview

Because WebAssembly has only integers and floats as primitive types i.e. supported as function argument types, it is often necessary to communicate with a Wasm module via direct memory manipulation. Writing to and reading from Wasm memory allows for transferring arbitrary data across the WebAssembly VM boundary.

To facilitate Wasm memory operations, Godot Wasm provides the [StreamPeerWasm](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-StreamPeerWasm) class accessible via the [`Wasm.stream` property](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#streampeerwasm-stream). This object uses Godot's familiar [StreamPeer](https://docs.godotengine.org/en/stable/classes/class_streampeer.html) interface.

The internal StreamPeerWasm class mirrors the `seek()` and `get_position()` methods of [StreamPeerBuffer](https://docs.godotengine.org/en/3.5/classes/class_streampeerbuffer.html#class-streampeerbuffer) with the addition of `seek()` returning a reference to the StreamPeer allowing chaining i.e. `wasm.stream.seek(0).get_u64()`.

Note that, as mentioned in Godot's  [StreamPeer documentation](https://docs.godotengine.org/en/stable/classes/class_streampeer.html#class-streampeer-method-put-string), writing strings via `put_string()` and `put_utf8_string()` will prepend four bytes containing the length of the string.

## Examples

The [Wasm Test example project](https://github.com/ashtonmeuser/godot-wasm/tree/master/examples/wasm-test) tests many of the capabilities of the StreamPeerWasm class and may provide some insight.

The [Wasm Visualizations example project](https://github.com/ashtonmeuser/godot-wasm/tree/master/examples/wasm-visualizations) makes heavy use of writing to and reading from Wasm module memory.

