## StreamPeerWasm

**Inherits:** [StreamPeer](https://docs.godotengine.org/en/stable/classes/class_streampeer.html)

Interact directly with exported WebAssembly module memory.

## Description

Interact directly with exported WebAssembly module memory.

## Methods

Return | Method
--|--
[StreamPeerWasm](Class-Documentation%3A-StreamPeerWasm) | [seek](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-StreamPeerWasm#streampeerwasm-seek--int-p_pos-) ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html) p_pos )
[int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_position](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-StreamPeerWasm#int-get_position-) ()

## Method Descriptions

### [StreamPeerWasm](Class-Documentation%3A-StreamPeerWasm) seek ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html) p_pos )

Set the memory offset of the [StreamPeer](https://docs.godotengine.org/en/stable/classes/class_streampeer.html).
Values will be read from and written to this position.
This method returns the `SteamPeerWasm` and can therefore be chained e.g. `wasm.stream.seek(0).get_64()`.

### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_position ()

The current memory offset of the [StreamPeer](https://docs.godotengine.org/en/stable/classes/class_streampeer.html).
Can be set using [seek](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-StreamPeerWasm#streampeerwasm-seek--int-p_pos-).
Note that this position is advanced by reading from or writing to memory using any of the familiar [StreamPeer](https://docs.godotengine.org/en/stable/classes/class_streampeer.html) methods.
For example, writing an integer using [`put_64()`](https://docs.godotengine.org/en/stable/classes/class_streampeer.html#class-streampeer-method-put-64) will advance the position by eight bytes (64 bits).