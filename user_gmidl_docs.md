# GMIDL Introduction

GMIDL (GameMaker Interface Definition Language) is how you describe your extension API. From one `.gmidl` file, extgen generates GML bindings, C++ bridge code, Android glue, iOS/tvOS glue, console integration, and CMake projects.

---

## Table of Contents

1. [Basic Structure](#1-basic-structure)
2. [Attributes](#2-attributes)
3. [Type Rules](#3-type-rules)
4. [Using type_hint](#4-using-type_hint)
5. [Collections](#5-collections)
6. [Optional Types](#6-optional-types)
7. [Functions](#7-functions)
8. [Classes (Structs)](#8-classes-structs)
9. [Enums](#9-enums)
10. [Quick Rules Summary](#10-quick-rules-summary)
11. [Special Types: Functions & Buffers](#11-special-types-functions--buffers)
12. [Constants](#12-constants)

---

## 1. Basic Structure

A GMIDL file looks like this:

```gmidl
[gml_api]
module MyExtension;

// Functions
[global, bind = typed_gml]
function my_function() : unit;

// Classes
[global]
class `[[MyStruct]]` prototype Object
{
    [field]
    property value : string { get; set; }
}

// Enums
[global, bind = typed_gml]
enum MyEnum {
    A,
    B
}
```

You define functions, classes (structs), and enums.

---

## 2. Attributes

Anything inside brackets `[...]` is an **attribute**. Attributes modify how extgen generates bindings, wrappers, metadata, and editor behavior.

```gmidl
[global, bind = typed_gml]
function my_function() : unit;
```

Attributes can be:

- **Flags** - `global`
- **Key/value pairs** - `bind = typed_gml`
- **Type modifiers** - `` type_hint = `uint64` ``

They can be applied to functions, classes, properties (`[field]`), class functions, and structs.

---

### Commonly Used Attributes

#### `global`

Marks a function or class as globally accessible in GML.

```gmidl
[global]
function do_something() : unit;
```

> [!IMPORTANT]
> GameMaker functions are globally accessible by default. `global` currently has no enforced namespace effect, but it exists for forward compatibility. When targeting environments that support namespaces (such as future GMRT-only builds), this attribute will affect symbol visibility. Always declare it explicitly when required by spec.

---

#### `bind = typed_gml`

Controls how a function binds to GML. `typed_gml` enables strict typed wrapper generation.

```gmidl
[bind = typed_gml]
function add(self, value : int32) : unit;
```

---

#### `field`

Marks a property as a generated struct field. Only properties marked `[field]` are generated.

```gmidl
[field]
property id : int32 { get; set; }
```

---

#### `type_hint`

Overrides or clarifies native typing. Used when marshaling needs explicit type control.

```gmidl
[field, type_hint = `uint64`]
property handle : gmval { get; set; }
```

---

#### `hidden`

Removes the symbol from GML auto-complete (IntelliSense). Can be applied to functions, properties, and classes. Does not change binding behavior.

```gmidl
[hidden]
function __internal_helper() : unit;
```

---

#### `start_fn`

Marks a function to be called automatically when the game starts.

```gmidl
[start_fn]
function initialize() : unit;
```

Rules: only one `start_fn` per module; cannot be used inside a class; must be a top-level function.

---

#### `finish_fn`

Marks a function to be called automatically when the game finishes.

```gmidl
[finish_fn]
function shutdown() : unit;
```

Rules: only one `finish_fn` per module; cannot be used inside a class; must be a top-level function.

---

### Attribute Constraints

- `start_fn` and `finish_fn` cannot be applied to class methods.
- A module cannot declare more than one of each.
- `field` only applies to properties.
- `hidden` only affects editor visibility.
- `global` exists for future namespace-aware targets.

---

## 3. Type Rules

There are two ways to declare types.

---

### A) Direct types

These can be written directly after `:`:

```
real
float
int32
uint32
int64
bool
string
object
array
gmval
func
unit  (return only)
```

```gmidl
function add(a: int32, b: int32) : int32;

property name : string;
```

---

### B) Everything else requires `type_hint`

Use `type_hint` when the type is:

- `uint8`, `int8`, `uint16`, `int16`, `uint64`
- `buffer`
- A custom enum
- A custom class
- Optional (`?`)
- A collection (`[]`)
- A fixed-size collection (`[X]`)

The hint value must be inside backticks:

```
type_hint = `...`
```

---

## 4. Using `type_hint`

#### uint64

```gmidl
[field, type_hint = `uint64`]
property channel_id : gmval { get; set; }
```

The visible type stays `gmval`; the real type is defined in `type_hint`.

---

#### Custom struct

```gmidl
[field, type_hint = `DiscordUserHandle`]
property user : gmval { get; set; }
```

---

#### Custom enum

```gmidl
[field, type_hint = `DiscordStatusType`]
property status : gmval { get; set; }
```

---

## 5. Collections

Collections require `type_hint`.

### Dynamic array

```gmidl
[field, type_hint = `uint64[]`]
property participants : gmval { get; set; }
```

### Fixed-size array

```gmidl
[field, type_hint = `uint8[16]`]
property key : gmval { get; set; }
```

---

## 6. Optional Types

Optionals require `type_hint`.

```gmidl
[field, type_hint = `uint64?`]
property parent_id : gmval { get; set; }
```

Features can be combined:

```gmidl
[field, type_hint = `DiscordUserHandle[]?`]
property users : gmval { get; set; }
```

---

## 7. Functions

### Parameters

```gmidl
function add(a: int32, b: int32) : int32;
```

When a parameter requires a special type:

```gmidl
function get_user([type_hint = `uint64`] user_id) : gmval;
```

---

### Return Types

Normal return type:

```gmidl
function get_count() : int32;
```

Custom or advanced return type - the `type_hint` goes in the function attributes:

```gmidl
[global, bind = typed_gml, type_hint = `DiscordCall`]
function get_call() : gmval;
```

| Location     | Where does `type_hint` go?          |
| ------------ | ----------------------------------- |
| Parameter    | Next to the parameter               |
| Return value | In the function attribute list      |

---

## 8. Classes (Structs)

Classes represent structured objects returned to GML. They generate native structs (C++, Java, ObjC, Swift), GML constructors, and optional class-bound functions.

### Required Format

```gmidl
[global]
class `[[StructName]]` prototype Object
{
    [field]
    property property_name : type { get; set; }

    [bind = typed_gml]
    function method_name(self, arg : type) : return_type;
}
```

### Rules

1. **Must have `[global]`.**
2. **Name must use special syntax** - inside backticks, wrapped in `[[ ]]`:
   ```gmidl
   class `[[User]]`
   ```
3. **Prototype must be `Object`.**
4. **Properties must** use the `property` keyword, be marked `[field]`, and include `{ get; set; }`.

---

### Class Functions

Classes may declare functions inside their body. These are structural GML methods, not native struct methods.

```gmidl
[global]
class `[[BenchmarkSuite]]` prototype Object
{
    [bind = typed_gml]
    function add(self, fun : func) : unit;

    [bind = typed_gml]
    function run_all(self) : unit;
}
```

**On the GML side**, the generated constructor includes these functions as struct members:

```gml
var suite = new BenchmarkSuite();
suite.add(my_func);
suite.run_all();
```

`self` is not passed manually in GML - the wrapper injects the struct instance as the first argument.

**On the native side**, extgen generates namespaced free functions:

```cpp
void BenchmarkSuite__add(const BenchmarkSuite& self, GMFunction fun);
void BenchmarkSuite__run_all(const BenchmarkSuite& self);
```

- The function name is prefixed with the class name.
- `self` is automatically typed as the containing class.
- You do not declare a type for `self` in GMIDL.

---

### Design Notes

Class functions use a free-function pattern at the native level. This keeps the ABI surface lightweight and works well with handle-based designs:

```gmidl
[field]
property handle : uint64 { get; set; }
```

Store a small native handle in the struct and implement all behavior via class functions that operate on that handle. This keeps native memory ownership controlled and the GML interface clean.

---

### Class Constraints

- Class functions must use normal GMIDL function syntax.
- The first parameter must be named `self`.
- `self` is resolved as the containing class type - no explicit type needed.
- Native structs do not receive member methods.
- Only properties marked `[field]` are generated as struct fields.
- `{ get; set; }` is required for all properties.
- Custom getters/setters are not supported.

---

## 9. Enums

### Required Format

```gmidl
[global, bind = typed_gml]
enum ActivityActionTypes
{
    Invalid = 0,
    Join = 1,
    JoinRequest = 5,
}
```

### Rules

1. Must have `[global]`.
2. `bind = typed_gml` produces a strongly-typed GML enum.
3. Underlying type can be specified directly for `int32`, `uint32`, `int64`:
   ```gmidl
   enum ErrorCode : int32
   {
       None = 0,
       NetworkError = 1
   }
   ```
   For other types (e.g. `uint8`), use `type_hint`:
   ```gmidl
   [global, type_hint = `uint8`]
   enum SmallEnum { A = 0, B = 1 }
   ```
4. Enum member values must be numeric integers.
5. Without an underlying type an enum is 64-bit (`int64`). The Android Java target can't use 64-bit enums, and generation fails with "Java enums cannot use 64-bit underlying types", so give enums an explicit type such as `: int32`.

---

## 10. Quick Rules Summary

### Direct types (no `type_hint` needed)

```
real  float  int32  uint32  int64  bool  string  object  array  gmval  func  unit
```

### Requires `type_hint`

- `uint8`, `int8`, `uint16`, `int16`, `uint64`
- `buffer`
- Custom enums and classes
- Arrays (`[]`), fixed arrays (`[X]`), optionals (`?`)

### Syntax summary

| Feature       | Syntax                  |
| ------------- | ----------------------- |
| Dynamic array | `Type[]`                |
| Fixed array   | `Type[4]`               |
| Optional      | `Type?`                 |
| Hint required | `` type_hint = `Type` `` |

---

### Complete example

```gmidl
[global, bind = typed_gml, type_hint = `DiscordCall`]
function get_call([type_hint = `uint64`] channel_id) : gmval;
```

- `channel_id` is `uint64`
- Return type is `DiscordCall`
- GML receives a typed struct

---

## 11. Special Types: Functions & Buffers

### Restrictions

`func` and `buffer` are **only allowed as function parameters**. They cannot be:

- Struct/class property types
- Function return types

---

### `func` → `GMFunction`

```gmidl
function do_something(callback: func) : unit;
```

In native C++, this becomes `GMFunction`.

```cpp
std::uint64_t getId() const;

template<class... Args>
void call(Args&&... args) const;
```

Functions passed from GML are represented as lightweight handles. They are cleaned up automatically when they go out of scope - no manual release needed.

**Calling back into GameMaker:**

```cpp
callback.call(123, "hello", myStruct);
```

Accepted argument types: numeric scalars, custom structs, custom enums, `std::string`, `std::string_view`, `const char*`.

**Thread safety:** `call()` is thread-safe. Data is queued internally and executed in GameMaker's next frame. Safe to call from worker threads.

---

### `buffer` → `GMBuffer`

```gmidl
function process_data([type_hint = `buffer`] data) : unit;
```

In native C++:

```cpp
struct GMBuffer {
    void* data() const noexcept;
    std::uint64_t length() const noexcept;

    GMBufferReader getReader();
    GMBufferWriter getWriter();
};
```

**Reading:**

```cpp
auto reader = buffer.getReader();
reader.read<T>();
reader.readBytes(ptr, size);
```

**Writing:**

```cpp
auto writer = buffer.getWriter();
writer.write<T>(value);
writer.writeBytes(ptr, size);
```

> [!IMPORTANT]
> Buffers are raw memory. You cannot write custom structs, enums, strings, or other complex types directly. Serialize them to raw bytes first.

**On Android (JNI):** buffers are represented as `java.nio.ByteBuffer`.

---

### Summary

| Type   | As parameter | As struct field | As return value |
| ------ | ------------ | --------------- | --------------- |
| `func`   | ✅ Yes       | ❌ No           | ❌ No           |
| `buffer` | ✅ Yes       | ❌ No           | ❌ No           |

Use `func` for async callbacks, `buffer` for binary payloads, structs for typed data, and enums for strongly typed states.

This restriction ensures a stable ABI and consistent cross-platform behavior (C++, GMRT, legacy runner, all supported platforms).

---

## 12. Constants

Declare a constant with `const`, a type and a value:

```gmidl
const MY_EXT_VERSION : int32 = 3;
const MY_EXT_NAME : string = "MyExtension";
```

Each constant becomes a GML `#macro` and a native constant with the same value:

| Output | Generated |
|---|---|
| GML | `#macro MY_EXT_VERSION 3` |
| C++ | `inline constexpr std::int32_t MY_EXT_VERSION = 3;` in `namespace gm_consts` (write `gm_consts::MY_EXT_VERSION`) |
| Java | `public static final int MY_EXT_VERSION = 3;` |

> [!IMPORTANT]
> The keyword is `const`. A line written with `constant` instead is accepted without an error, but generates nothing.
