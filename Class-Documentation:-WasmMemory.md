## WasmMemory

**Inherits:** [StreamPeer](https://docs.godotengine.org/en/stable/classes/class_streampeer.html)

Interact directly with exported WebAssembly module memory.

## Description

Interact directly with exported WebAssembly module memory.

## Methods

Return | Method
--|--
[int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_position](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-WasmMemory#int-get_position-) ()
[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [inspect](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-WasmMemory#wasmmemory-inspect-) ()
[Error](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-error) | [grow](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-WasmMemory#error-grow--int-pages-) ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html) pages )
[WasmMemory](Class-Documentation%3A-WasmMemory) | [seek](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-WasmMemory#wasmmemory-seek--int-p_pos-) ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html) p_pos )

## Method Descriptions

### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_position ()

The current memory offset of the [StreamPeer](https://docs.godotengine.org/en/stable/classes/class_streampeer.html).
Can be set using [seek](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-WasmMemory#wasmmemory-seek--int-p_pos-).
Note that this position is advanced by reading from or writing to memory using any of the familiar [StreamPeer](https://docs.godotengine.org/en/stable/classes/class_streampeer.html) methods.
For example, writing an integer using [`put_64()`](https://docs.godotengine.org/en/stable/classes/class_streampeer.html#class-streampeer-method-put-64) will advance the position by eight bytes (64 bits).

### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) inspect ()

Inspect the minimum, maximum, and current memory sizes.

### [Error](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-error) grow ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html) pages )

Grow the memory by a number of pages.
Per WebAssembly specifications, each memory page is 65536 bytes.
Memory can be created by an instantiated Wasm module or created externally to be used as a module import.
External memory must be grown before being used as a module import.
Allocated memory can not be decreased i.e. grown by a negative number of pages.

### [WasmMemory](Class-Documentation%3A-WasmMemory) seek ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html) p_pos )

Set the memory offset of the [StreamPeer](https://docs.godotengine.org/en/stable/classes/class_streampeer.html).
Values will be read from and written to this position.
This method returns the `SteamPeerWasm` and can therefore be chained e.g. `wasm.memory.seek(0).get_64()`.

