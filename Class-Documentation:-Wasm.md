## Wasm

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

Compile, instantiate, and interact with a WebAssembly module.

## Description

The `Wasm` class is the top-level entity you'll deal with when interacting with a WebAssembly module from GDScript. Each `Wasm` instance contains at most one instantiated Wasm module.

At a high-level, the following steps must be completed to run a Wasm module.
1. Compile the bytecode (via `Wasm.compile()`)
1. Instantiate the module (via `Wasm.instantiate()`)

Note that a convenience method, `Wasm.load()`, is provided to combine the above steps into a single method call.

The `Wasm` class holds a reference to an instantiated Wasm modules memory accessible via the [`StreamPeerWasm`](Class-Documentation%3A-StreamPeerWasm) class.

## Overview

### Properties

Type | Property
--|--
[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [permissions](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#dictionary-permissions)
[StreamPeerWasm](Class-Documentation%3A-StreamPeerWasm) | [stream](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#streampeerwasm-stream)


### Methods

Return | Method
--|--
[Error](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-error) | [compile](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#error-compile--packedbytearray-bytecode-) ( [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html) bytecode )
[Error](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-error) | [instantiate](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#error-instantiate--dictionary-imports-) ( [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) imports )
[Error](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-error) | [load](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#error-load--packedbytearray-bytecode-dictionary-imports-) ( [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html) bytecode, [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) imports )
[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [inspect](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#dictionary-inspect-) ()
[Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html#class-variant) | [global](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#variant-global--string-name-) ( [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name )
[Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html#class-variant) | [function](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#variant-function--string-name-array-args-) ( [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name, [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) args )
[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_permission](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#bool-has_permission--string-permission-) ( [String](https://docs.godotengine.org/en/stable/classes/class_string.html) permission )

## Property Descriptions

### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) permissions

- void permissions ( [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) update )
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_permissions ()

WASI permissions for the `Wasm` instance.

### [StreamPeerWasm](Class-Documentation%3A-StreamPeerWasm) stream

- [StreamPeerWasm](Class-Documentation%3A-StreamPeerWasm) get_stream ()

A [StreamPeer](https://docs.godotengine.org/en/stable/classes/class_streampeer.html)-like interface for interacting with the memory of an instantiated Wasm module.

## Method Descriptions

### [Error](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-error) compile ( [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html) bytecode )

Compile the Wasm module provided Wasm binary `bytecode`.
This must be called before instantiating the module. Alternatively, the module can be compiled and instantiated in a single step with [load](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#error-load--packedbytearray-bytecode-dictionary-imports-).

### [Error](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-error) instantiate ( [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) imports )

Instantiate a compiled Wasm module.
Before this can be called, the module must be compiled via [compile](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#error-compile--packedbytearray-bytecode-).
Imported functions can be provided in [code]import_map[/code] in the form `var imports = { "functions": { "index.function": [self, "function"] } }`.
Each key of the `import_map.functions` should be an array whose members are the object containing the imported method and a string specifying the name of the method.
Alternatively, the module can be compiled and instantiated in a single step with [load]().

### [Error](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-error) load ( [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html) bytecode, [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) imports )

Compile and instantiate a Wasm module in a single step.
Equivalent to calling [compile](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#error-compile--packedbytearray-bytecode-) and [instantiate](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#error-instantiate--dictionary-imports-).

### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) inspect ()

Inspect the imports, exports, and memories of a compiled Wasm module.
Note that this may be called before instantiating a module and may even inform the imports provided [instantiate](https://github.com/ashtonmeuser/godot-wasm/wiki/Class-Documentation:-Wasm#error-instantiate--dictionary-imports-).

### [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html#class-variant) global ( [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name )

Access an exported global of the instantiated Wasm module.
Returns either a single float or integer.

### [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html#class-variant) function ( [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name, [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) args )

Call an exported function of the instantiated Wasm module.
The `args` argument array must be provided even if no arguments are required.
Returns either a single float or integer.

### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_permission ( [String](https://docs.godotengine.org/en/stable/classes/class_string.html) permission )

Checks if the `Wasm` instance has permission for the `permission` argument.
