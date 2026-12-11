# Migrating a legacy extension to extgen

This page is for anyone with an existing GameMaker extension, the kind you set up by hand in the IDE's extension
editor, who wants to move it to the extension generator (extgen). It compares the old way and the new way side by
side. Each section has a short **"In short"** for readers new to native code, followed by the technical detail.

---

## In short: what changes

In a legacy extension, **you** keep three things in step by hand:

1. **The function list in the IDE.** For each function you type the name, the external name, the argument types
   (`real` or `string`) and the return type.
2. **The native code.** That means a DLL, dylib or so for desktop, a Java class for Android and an Objective-C class
   for iOS. Each one exports functions with exactly those names and types.
3. **Any GML** that turns the raw values into something friendlier for your users, such as ds_maps, async events and
   buffer addresses.

With extgen you write **one file**, a `.gmidl` spec, that says what your API looks like. extgen then generates:

- the function list in the extension's `.yy` (you no longer edit it in the IDE);
- the GML wrapper functions, enums and macros your users call;
- the native "glue" for every platform you turn on. Your own code only has to fill in ordinary C++, Java or
  Objective-C functions with normal types (`int32_t`, `std::string`, structs, enums, callbacks);
- a CMake project that builds the native library for each platform;
- the extra files that let the **same extension work on both the current runner and GMRT**.

You still write the actual logic. What goes away is the hand-written plumbing between GML and native code.

---

## Old vs new at a glance

| | Legacy extension | extgen |
|---|---|---|
| **Where the API is defined** | The IDE's extension editor, one function at a time | A `.gmidl` file, regenerated with `extgen --config config.json` |
| **Argument types** | `real` (a C `double`) or `string` (a C `char*`) | `bool`, `int8` to `int64`, `uint8` to `uint64`, `float`, `real`, `string`, enums, structs, arrays, optionals, buffers, functions |
| **Return types** | `real` or `string` | Any of the above except `buffer` and `func` |
| **Number of arguments** | Limited by the runner's calling convention for native functions | No practical limit. Anything beyond plain numbers and strings is packed into a buffer by the generated GML |
| **Buffers** | You pass `buffer_get_address(buf)` and the size yourself | A `buffer` parameter. Native code gets a `GMBuffer`, with a reader and a writer, and Java gets a `ByteBuffer` |
| **Handles and pointers** | Passed as a `real` (which loses precision above 2^53) or as a `string` | `uint64` (or a struct holding one) carries it exactly |
| **Constants** | The extension's *Constants* list in the IDE | `const NAME : type = value;` in the spec, which becomes a GML `#macro` plus a native constant |
| **Enums** | `#macro`s or plain numbers | `enum` in the spec, which becomes a real GML `enum` and a native `enum class` |
| **Returning several values** | A ds_map, a JSON string, or several calls | Return a struct, which becomes a GML struct built by a generated constructor |
| **Calling back into GML** | `CreateAsynEventWithDSMap`, then an *Async - Social* event that reads `async_load` | Take a `func` parameter and call `callback.call(...)` from native code. It runs on the next frame, and calling it from any thread is safe |
| **Init / final functions** | The *Init* and *Final* fields of the extension file | `[start_fn]` and `[finish_fn]` on a function in the spec |
| **Desktop (Windows / macOS / Linux)** | You build the DLL, dylib or so yourself and add it as an extension file | CMake presets generated per platform. The post-build step copies the library into the extension |
| **Android** | A Java class, named as the extension's *Class Name* | A generated `HelloSumInternal` base class and interface. You extend the base class and implement the interface. Kotlin and JNI (C++) are also supported |
| **iOS / tvOS** | An Objective-C class, named as the extension's *Class Name* | A generated protocol and base class (Objective-C), or Swift, or plain C++ ("native"), packaged as an XCFramework |
| **Consoles** | Per-platform projects you maintain | CMake presets for Switch, PS4, PS5 and Xbox |
| **HTML5 / GX.games** | A `.js` file whose functions have the same names | **No extgen target.** See [HTML5](#html5-and-gxgames) |
| **GMRT** | Legacy extensions don't run on GMRT | Turn on `gamemaker.injectors` and the same extension runs on GMRT and the current runner |

---

## How a call works

### In short

Before, when GML called your extension function, the runner called your native function directly. It could only
pass numbers and strings. Now, simple functions still work that way. For anything richer, a generated GML wrapper
first packs the arguments into a buffer, and generated native code unpacks them before calling your function. You
never see the packing.

### Technical

**Legacy.** Every function in the extension's `.yy` has a `kind`, an `externalName`, `args` (`1` = string,
`2` = real) and a `returnType`. On desktop the runner looks up `externalName` in the library and calls it with C
types, `double` or `char*`. On Android it finds a method with that name on the Java class, and on iOS on the
Objective-C class (on iOS the runner matches the selector by its first part and the argument count). The runner
caps the number of arguments for these calls, so a function with many arguments had to be split, or had to take a
buffer address.

**extgen.** extgen still writes ordinary extension functions into the `.yy`, but chooses their shape for you:

- **The function takes only numbers and strings, and returns a number or a string**, as `hello_sum` and
  `hello_greet` do below. It is registered exactly as before, with `name` = `hello_sum`, `externalName` =
  `__EXT_NATIVE__hello_sum` and `args` = `[2, 2]`. GML calls it directly, and there is no wrapper.
- **Anything else** (an int64, a struct, an array, an enum, a buffer or a callback). The `.yy` function becomes a
  hidden `__hello_fill(arg_buffer, length)`. A generated GML function `hello_fill(...)` checks the arguments,
  writes them into a shared buffer and calls it. The generated native function reads them back, calls **your**
  `hello_fill(...)` with real C++ types, and writes the result back the same way.
- **Helpers for callbacks and buffers.** If the spec uses callbacks or buffers, extgen also adds the hidden functions
  `__<Ext>_invocation_handler` and `__<Ext>_queue_buffer`. A per-frame `time_source` in the shared runtime script
  (`ExtensionCore_runtime.gml`) uses them to deliver queued callbacks.
- **GMRT.** With `"injectors": {}` in the config, extgen also writes `<extension>/injections/*.cpp`, which the GMRT
  compiler picks up. They set up the extension and wire `start_fn` and `finish_fn` to game start and end.

So the same library and the same GML API work on the current runner and on GMRT.

---

## Mapping your types

### Parameters and return values

| You had (legacy) | Use in GMIDL | Native C++ gets | Java gets | Notes |
|---|---|---|---|---|
| `real` holding any number | `real` | `double` | `double` | Same as before |
| `real` holding a whole number | `int32` (or `uint32`, `int64`) | `std::int32_t` … | `int` / `long` | The wrapper checks the value is a number |
| `real` used as true/false | `bool` | `bool` | `boolean` | |
| `real` holding a handle or pointer | `` [type_hint = `uint64`] h `` | `std::uint64_t` | `long` | A `real` only holds whole numbers exactly up to 2^53 |
| `string` | `string` | `std::string_view` in, `std::string` out | `String` | You no longer need a static `char*` to return a string. The generated code keeps it alive |
| `string` holding a pointer | `uint64` as above | | | |
| `buffer_get_address(b)` plus the size | `` [type_hint = `buffer`] data `` | `gm::wire::GMBuffer` (`data()`, `length()`, `getReader()`, `getWriter()`) | `java.nio.ByteBuffer` | The GML caller now passes the buffer itself |
| A ds_map or JSON string of several values | A struct (`class `[[Name]]` prototype Object`) | A C++ `struct` | A Java class | Returned to GML as a struct made by a generated constructor |
| A ds_list or array of numbers | `` type_hint = `int32[]` `` (or `` `real[4]` `` for a fixed size) | `std::vector<…>` / `std::array<…>` | | |
| "Might be missing" (`-1`, `""` or `undefined` as a sentinel) | `` type_hint = `uint64?` `` | `std::optional<…>` | | |
| A script index, method or function | `func` | `gm::wire::GMFunction` | `GMFunction` | See [Callbacks](#async-events-become-callbacks) |
| Anything, decided at run time | `gmval` | `GMValue` | `GMValue` | Use it sparingly. Prefer a real type |

Types that need a `type_hint` (`uint8`, `int8`, `uint16`, `int16`, `uint64`, `buffer`, enums, structs, arrays and
optionals) are written as `` [type_hint = `T`] name `` on a parameter, or as `` type_hint = `T` `` in the function's
attribute list for the return type. The [GMIDL Introduction](user_gmidl_docs) has the full rules.

`func` and `buffer` can only be parameters. They can't be struct fields or return values.

### Constants and macros

Legacy: the extension's *Constants* list, which shows up in GML as names. In extgen you declare a constant in the
spec:

```gmidl
const HELLO_VERSION : int32 = 3;
```

This generates `#macro HELLO_VERSION 3` in the GML script, `inline constexpr std::int32_t HELLO_VERSION = 3;` in C++
and `public static final int HELLO_VERSION = 3;` in Java, so all sides share one value.

In C++, constants live in `namespace gm_consts`, enums in `gm_enums` and structs in `gm_structs`. The generated
`src/native/<Ext>_native.cpp` starts with `using namespace` for `gm_structs` and `gm_enums` but not for
`gm_consts`, so write `gm_consts::HELLO_VERSION`.

### Enums

Where you used a set of `#macro`s for related values, declare an enum and give it an explicit integer type:

```gmidl
[global, bind = typed_gml]
enum HelloMode : int32
{
    Fast = 0,
    Precise = 1,
}
```

> [!IMPORTANT]
> Give enums an explicit type, such as `: int32`. Without one the enum is 64-bit, and generating the Android Java
> target fails with "Java enums cannot use 64-bit underlying types".

---

## Async events become callbacks

### In short

Before, your native code raised an *Async - Social* event, and you read the result from `async_load` in an object's
event. Callbacks are the intended replacement, and we recommend them: your GML passes a function when it calls the
extension, and the native code calls that function when the work is done. The result arrives where the call was
made, with real types, instead of in a shared event that every async result passes through.

### Technical

Legacy:

```cpp
// native
int map = CreateDsMap(0);
DsMapAddString(map, "type", "download_done");
DsMapAddDouble(map, "id", requestId);
CreateAsynEventWithDSMap(map, EVENT_OTHER_SOCIAL);
```

```gml
// Async - Social event of some object
if (async_load[? "type"] == "download_done") { ... }
```

extgen:

```gmidl
[global, bind = typed_gml]
function hello_download(url : string, on_done : func) : unit;
```

```cpp
void hello_download(std::string_view url, const gm::wire::GMFunction& on_done)
{
    std::thread([url = std::string(url), on_done] {
        auto bytes = do_download(url);
        on_done.call(bytes.size());   // safe from a worker thread; runs on GameMaker's next frame
    }).detach();
}
```

```gml
hello_download("https://example.com/file", function(_size) {
    show_debug_message($"downloaded {_size} bytes");
});
```

`call()` takes numbers, strings, enums and generated structs. Calls are queued and run on the next frame, always on
the game thread. Each GML function passed in is cleaned up when the native `GMFunction` no longer refers to it.

---

## Init and final functions

| Legacy | extgen |
|---|---|
| The *Init* field of the extension file names a function the runner calls at start | `[start_fn] function hello_init() : unit;` |
| The *Final* field names one it calls at the end | `[finish_fn] function hello_shutdown() : unit;` |

Only one of each is allowed per module, and they must be top-level functions, not class methods. extgen writes them
into the `.yy` for the current runner and into the GMRT injections for GMRT.

---

## Platforms

### Desktop (Windows, macOS, Linux)

Legacy: you built a library with exported functions, for example
`extern "C" __declspec(dllexport) double hello_sum(double a, double b)`, and added it to the extension as a file,
with a proxy file for each extra platform.

extgen: implement the functions declared in `code_gen/native/<Ext>Internal_native.h` in
`src/native/<Ext>_native.cpp`. The exports, `extern "C"`, `GMEXPORT` and argument conversion are all generated.
Build with the presets (`cmake --preset win-x64-release` and so on). The post-build step copies the library into the
extension. One source tree serves every desktop and console platform. Split it with `OS_WINDOWS`, `OS_ANDROID` and
the other defines, or with per-platform folders in `src/CMakeLists.txt`.

### Android

Legacy: a Java class (the extension's *Class Name*) whose public methods match the extension functions, using
`double` and `String` only.

extgen, Java mode (`"android": { "mode": "java" }`):

- `AndroidSource/Java/code_gen/<Ext>Interface.java` lists the methods to implement, with real Java types.
- `AndroidSource/Java/code_gen/<Ext>Internal.java` is a generated base class that extends `RunnerSocial` and unpacks
  the buffers.
- `AndroidSource/Java/<Ext>.java` is your class: `public class <Ext> extends <Ext>Internal`. Implement the interface
  methods here. When you add a function to the spec and regenerate, the compiler tells you what is missing.
- The `.yy`'s Android class name is set for you.

Kotlin (`"mode": "kotlin"`) works the same way. `"mode": "jni"` builds your C++ for Android instead, so Android
shares the desktop code.

### iOS and tvOS

Legacy: an Objective-C class (the extension's *Class Name*) with methods like
`-(double) hello_sum:(double)a Arg2:(double)b`. The runner matches the first part of the name and the argument
count, and the labels after the first part don't matter.

extgen, Objective-C mode (`"ios": { "mode": "objc" }`):

- `code_gen/ios/<Ext>Internal_ios.h` declares a protocol `<Ext>Interface` with real types, for example
  `- (double)hello_sum:(double)a b:(double)b;` and `- (std::string)hello_greet:(std::string_view)name;`. It is
  Objective-C++, so C++ types work.
- `src/ios/<Ext>_ios.mm` holds your class, `@interface <Ext> : <Ext>Internal <<Ext>Interface>`.
- extgen sets the class name and adds `-ObjC` to the linker flags in the `.yy`.
- Build an XCFramework with the `package_ios_xcframework` target. While developing, use the `integrate_gamemaker`
  target to link your sources into the Xcode project that GameMaker exported (see
  [Implementation Workflow](user_impl_workflow#ios--tvos-objc-swift-native-modes)).

Swift (`"mode": "swift"`) works the same way. `"mode": "native"` reuses the C++ from `src/native`.

### HTML5 and GX.games

extgen doesn't generate anything for HTML5 or GX.games yet. If your legacy extension has a `.js` file for those
targets, keep it in the extension. extgen only rewrites the function list of the extension file named in
`config.json`, and leaves the extension's other files alone.

### Consoles

See [Console Setup](console_setup). The same `src/native` code builds for Switch, PS4 and PS5 with the generated
presets. SDK paths go in your own `CMakeUserPresets.json` and are never committed.

---

## Worked example: "hello world" on every platform

This is the issue's example, a function that adds two numbers, plus one that greets by name, on desktop, Android and
iOS.

### Before (legacy)

The extension editor: one extension file with two functions.

| Name | External name | Arguments | Returns |
|---|---|---|---|
| `hello_sum` | `hello_sum` | real, real | real |
| `hello_greet` | `hello_greet` | string | string |

Windows, macOS and Linux (`HelloSum.cpp`, built into `HelloSum.dll`, `.dylib` or `.so` by hand):

```cpp
#include <string>

#if defined(_WIN32)
#define fn_export extern "C" __declspec(dllexport)
#else
#define fn_export extern "C" __attribute__((visibility("default")))
#endif

fn_export double hello_sum(double a, double b) { return a + b; }

fn_export char* hello_greet(char* name)
{
    static std::string s;          // must outlive the call
    s = std::string("Hello, ") + name;
    return (char*)s.c_str();
}
```

Android (`HelloSum.java`, with *Class Name* `HelloSum`):

```java
package ${YYAndroidPackageName};

public class HelloSum {
    public double hello_sum(double a, double b) { return a + b; }
    public String hello_greet(String name) { return "Hello, " + name; }
}
```

iOS (`HelloSum.h` / `HelloSum.mm`, with *Class Name* `HelloSum`):

```objc
@interface HelloSum : NSObject
- (double)hello_sum:(double)a Arg2:(double)b;
- (NSString*)hello_greet:(char*)name;
@end

@implementation HelloSum
- (double)hello_sum:(double)a Arg2:(double)b { return a + b; }
- (NSString*)hello_greet:(char*)name { return [NSString stringWithFormat:@"Hello, %s", name]; }
@end
```

HTML5 (`HelloSum.js`):

```js
function hello_sum(a, b) { return a + b; }
function hello_greet(name) { return "Hello, " + name; }
```

### After (extgen)

**1. Create the extension in the IDE.** Make an extension `HelloSum` with one generic file, `HelloSum.ext`. Create
empty scripts `HelloSum_api` and `ExtensionCore_runtime`. extgen fills them but won't add assets to your project.

**2. Initialise.** Run `extgen --init <project>/extensions/HelloSum/source`.

**3. `spec.gmidl`:**

```gmidl
[gml_api]
module HelloSum;

[global, bind = typed_gml]
function hello_sum(a : real, b : real) : real;

[global, bind = typed_gml]
function hello_greet(name : string) : string;
```

**4. `config.json`.** Paths are relative to this file.

```json
{
  "$schema": "./extgen.schema.json",
  "root": "./",
  "input": "spec.gmidl",
  "gamemaker": {
    "wrappers":  { "outputFile": "../../../scripts/HelloSum_api/HelloSum_api.gml" },
    "runtime":   { "outputFile": "../../../scripts/ExtensionCore_runtime/ExtensionCore_runtime.gml" },
    "extension": { "mode": "patch", "outputFile": "../HelloSum.yy" },
    "injectors": {}
  },
  "targets": {
    "windows": {},
    "macos":   {},
    "linux":   {},
    "android": { "mode": "java" },
    "ios":     { "mode": "objc" }
  }
}
```

**5. Generate.** Run `extgen --config config.json`.

**6. Implement.**

`src/native/HelloSum_native.cpp`, for Windows, macOS, Linux and consoles:

```cpp
#include "HelloSum_native.h"

double hello_sum(double a, double b) { return a + b; }

std::string hello_greet(std::string_view name) { return "Hello, " + std::string(name); }
```

`AndroidSource/Java/HelloSum.java`:

```java
package ${YYAndroidPackageName};

public class HelloSum extends HelloSumInternal {
    @Override public double hello_sum(double a, double b) { return a + b; }
    @Override public String hello_greet(String name) { return "Hello, " + name; }
}
```

`src/ios/HelloSum_ios.mm`:

```objc
#import "HelloSum_ios.h"

@implementation HelloSum
- (double)hello_sum:(double)a b:(double)b { return a + b; }
- (std::string)hello_greet:(std::string_view)name { return "Hello, " + std::string(name); }
@end
```

**7. Build.** Run `cmake --preset win-x64-release` then `cmake --build --preset win-x64-release` (and the same for
macOS and Linux). For iOS, build the `package_ios_xcframework` target.

**8. Use it.** The GML is unchanged from the legacy version:

```gml
show_debug_message(hello_sum(2, 3));        // 5
show_debug_message(hello_greet("World"));   // Hello, World
```

### Going further: the same sample with richer types

```gmidl
const HELLO_VERSION : int32 = 3;

[global, bind = typed_gml]
enum HelloMode : int32 { Fast = 0, Precise = 1, }

[global, bind = typed_gml]
function hello_fill([type_hint = `buffer`] data, value : int32) : unit;

[global, bind = typed_gml]
function hello_later(callback : func) : unit;
```

```cpp
void hello_fill(gm::wire::GMBuffer data, std::int32_t value)
{
    auto* p = static_cast<std::int32_t*>(data.data());
    for (std::uint64_t i = 0; i < data.length() / sizeof(std::int32_t); ++i) p[i] = value;
}

void hello_later(const gm::wire::GMFunction& callback) { callback.call(gm_consts::HELLO_VERSION); }
```

```gml
var _b = buffer_create(16, buffer_fixed, 4);
hello_fill(_b, 7);                                    // fills the buffer with 7s
hello_later(function(_v) { show_debug_message(_v); }); // prints 3 on the next frame
```

---

## Migration checklist

1. **List what you have.** For every function, note its name, arguments, return value and what the numbers and
   strings really are: a handle, a bool, a buffer address, a JSON blob. Note your constants, your init and final
   functions, and every async event you raise.
2. **Write the spec.** Give each argument its real type, not `real` or `string`. Turn handles into `uint64`,
   buffer addresses into `buffer`, JSON or ds_map results into structs, related macros into enums, and async events
   into `func` callbacks (recommended).
3. **Point `config.json` at the existing extension.** Use `"mode": "patch"`, with `extensionName` and
   `extensionFileName` if they differ from the module name. extgen **replaces the function list of that one
   extension file**. Your other files, such as a `.js` for HTML5, are left alone.
4. **Generate, then fix the compile errors.** The generated headers and interfaces declare every function. Missing
   or mismatched implementations show up as build errors, which serve as your to-do list.
5. **Move your logic** from the old exports into the new functions. Delete the hand-written exports, `fn_export`
   macros and static string buffers.
6. **Update your GML.** Simple number and string functions keep the same names and behaviour. Replace
   `async_load` handlers with callbacks, and `buffer_get_address` calls with the buffer itself.
7. **Turn on `"injectors": {}`** so the extension also runs on GMRT.
8. **Test on each platform**, including GMRT.
