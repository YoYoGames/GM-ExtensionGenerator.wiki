# extgen - User CLI Documentation

**extgen** is a **schema-driven code generator** for **GameMaker native extensions**.
It generates **language bindings**, **platform glue code**, and **CMake build systems** for all supported GameMaker targets from a single IDL input.

This document explains **how to use extgen**, **how to configure it**, and **what each option does**.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Installation & Invocation](#-2-installation--invocation)
3. [Project Initialization](#-3-project-initialization---init)
4. [Configuration File Overview](#%EF%B8%8F-4-configuration-file-overview)
5. [Profiles](#%EF%B8%8F-5-profiles)
6. [GameMaker Generation](#6-gamemaker-generation-gamemaker)
7. [Targets (Platforms)](#-7-targets-platforms)

   * [Desktop](#desktop-targets)
   * [Android](#android)
   * [Apple Mobile (iOS / tvOS)](#apple-mobile-ios--tvos)
   * [Consoles](#-consoles)
8. [Build System Configuration](#%EF%B8%8F-8-build-system-configuration-build)
9. [Extras (Documentation)](#-9-extras)
10. [Path Resolution Rules](#-10-path-resolution-rules)
11. [Common Workflows](#-11-common-workflows)
12. [Minimal Examples](#-12-minimal-examples)

---

## 1. Overview

extgen takes a **GMIDL schema** (`.gmidl`, `.json`, etc.) and produces:

* C++ native bindings
* GML bindings
* Platform glue code (Android, iOS, consoles, etc.)
* A complete **CMake project**
* Optional documentation

Everything is controlled through a **JSON configuration file** validated by a generated **JSON Schema**.

If the schema validates, extgen will run.

---

## 🚀 2. Installation & Invocation

### Basic usage

```bash
extgen --config path/to/config.json
```

### Initialize a new project

```bash
extgen --init path/to/folder
```

This creates:

* `config.json`
* `extgen.schema.json`

The config file automatically references the schema for editor validation and auto-completion.

---

## 🏁 3. Project Initialization (`--init`)

When you run:

```bash
extgen --init ./my-extension
```

extgen will:

1. 🧾 Generate a **JSON Schema** describing all supported options
2. 📄 Create a minimal `config.json`
3. 🔗 Automatically set the `$schema` property

You can immediately open `config.json` in any schema-aware editor
(**VS Code recommended**).

---

## 🗂️ 4. Configuration File Overview

A simplified configuration file looks like this:

```json
{
  "$schema": "./extgen.schema.json",
  "input": "./api.gmidl",
  "root": "./",
  "profile": "Full",
  "gamemaker": { ... },
  "targets": { ... },
  "build": { ... },
  "extras": { ... }
}
```

### Top-level fields

| Field       | Description                            |
| ----------- | -------------------------------------- |
| `$schema`   | Path to the JSON schema (auto-managed) |
| `input`     | Path to the GMIDL input file           |
| `root`      | Root output directory                  |
| `profile`   | Controls what extgen emits             |
| `gamemaker` | GameMaker artifacts configuration      |
| `targets`   | Platform targets                       |
| `build`     | CMake & build settings                 |
| `extras`    | Optional generators (docs, etc.)       |

---

## 🎛️ 5. Profiles

The `profile` field controls **what categories of output** are generated.

```json
"profile": "Full"
```

### Available profiles

| Profile        | Meaning                                    |
| -------------- | ------------------------------------------ |
| `Full`         | Emit bindings + native code + build system |
| `BindingsOnly` | Emit GML / language bindings only          |
| `BuildOnly`    | Emit only CMake & build files              |

This allows workflows like:

* 🔁 Updating bindings without touching native code
* 🏗️ Regenerating build files only

---

## 6. GameMaker Generation (`gamemaker`)

Controls all GameMaker-related outputs. This is split into **four independent generators**:

* **`wrappers`** → generated GML API wrappers (what your game calls)
* **`runtime`** → runtime support (GMExtensionCore support code)
* **`yy`** → `.yy` generation or patching (function declarations + extension metadata integration)
* **`injectors`** → optional integration helpers (project/asset injection outputs)

Example:

```json
"gamemaker": {
  "wrappers": {
    "enabled": true,
    "outputFile": "extension.gml"
  },
  "runtime": {
    "enabled": true,
    "outputFile": "ext_runtime.gml"
  },
  "yy": {
    "enabled": true,
    "outputFile": "./declarations.yy",
    "mode": "patch",
    "extensionName": "OperaAds",
    "extensionFileName": "OperaAds.yy",
    "patchFrameworks": true
  },
  "injectors": {
    "enabled": false,
    "outputFolder": "./injectors"
  }
}
```

---

### `wrappers`

Generated GML wrapper API (the functions your GML code calls).

| Field        | Description               |
| ------------ | ------------------------- |
| `enabled`    | Enable wrapper generation |
| `outputFile` | Output `.gml` file path   |

> [!IMPORTANT]
> extgen does **not** create GameMaker IDE assets.
> `wrappers.outputFile` should point to an **existing `.gml` script asset** in your extension (or a path you manage as part of your build/export flow).

---

### `runtime`

Emits the runtime support code required by generated wrappers (GMExtensionCore support functions).

| Field        | Description             |
| ------------ | ----------------------- |
| `enabled`    | Enable runtime emission |
| `outputFile` | Output `.gml` file path |

> [!NOTE]
> This is the support layer used by the generated bindings (often referred to as the official **GMExtensionCore**).

---

### `yy`

Controls generation/patching of `.yy` content related to your extension’s function declarations and metadata.

| Field               | Description                                                                  |
| ------------------- | ---------------------------------------------------------------------------- |
| `enabled`           | Enable `.yy` generation/patching                                             |
| `outputFile`        | Output path for the generated `.yy` (or patch output)                        |
| `mode` *(required)* | `"plain"` or `"patch"`                                                       |
| `extensionName`     | Optional extension display name (used by patch mode)                         |
| `extensionFileName` | Optional extension `.yy` filename (used by patch mode)                       |
| `patchFrameworks`   | When patching, also patch iOS/tvOS frameworks/link settings where applicable |

#### `yy.mode`

* **`plain`**
  Produces a standalone `.yy` snippet/output which you can append/merge manually.

* **`patch`**
  Produces an updated extension `.yy` by patching the target file (recommended for automation).

> [!IMPORTANT]
> If you use `patch` mode, you should treat the extension `.yy` as **build-managed** output.
> This keeps function declarations in sync with GMIDL without manual edits.

---

### `injectors`

Optional output for integration helpers.

| Field          | Description                            |
| -------------- | -------------------------------------- |
| `enabled`      | Enable injector output generation      |
| `outputFolder` | Folder to write injector scripts/files |

> [!IMPORTANT]
> This should be enabled if your extension needs to target GMRT.

---

## 🌍 7. Targets (Platforms)

All native output is **target-driven**.
Each enabled target activates platform-specific emitters and build presets.

### Common target fields

| Field          | Description                      |
| -------------- | -------------------------------- |
| `enabled`      | Enable this platform             |
| `outputFolder` | Where the final binary is copied |

---

### Desktop Targets

#### Windows / macOS / Linux

```json
"windows": {
  "enabled": true,
  "outputFolder": "../"
}
```

These targets:

* Require C++
* Emit shared libraries
* Generate CMake presets automatically

---

### Android

```json
"android": {
  "enabled": true,
  "mode": "jni",
  "outputFolder": "../AndroidSource"
}
```

#### Modes

| Mode     | Description                    |
| -------- | ------------------------------ |
| `java`   | Java bridge (source only)      |
| `kotlin` | Kotlin bridge (source only)    |
| `jni`    | Pure JNI (C++ native bindings) |

> [!NOTE]
>
> * `jni` mode **requires C++ bindings**
> * `java` and `kotlin` modes generate source only
>   (no native build presets)

---

### Apple Mobile (iOS / tvOS)

```json
"ios": {
  "enabled": true,
  "mode": "native",
  "sourceFolder": "./ios",
  "sourceFilename": "{0}_ios",
  "outputFolder": "../iOSSourceFromMac"
}
```

#### Modes

| Mode     | Description                        |
| -------- | ---------------------------------- |
| `objc`   | Objective-C bridge                 |
| `swift`  | Swift bridge                       |
| `native` | Obj-C wrapper over C++ native core |

> [!NOTE]
>
> `native` mode **requires C++ bindings**.

---

### 🎮 Consoles

Supported consoles:

* Xbox
* PlayStation 4
* PlayStation 5
* Nintendo Switch

Example:

```json
"ps5": {
  "enabled": true,
  "outputFolder": "../"
}
```

#### Nintendo Switch Configuration

Nintendo Switch builds require additional configuration due to NDA compliance requirements.

```json
"switch": {
  "enabled": true,
  "outputFolder": "../"
}
```

**Important:** Nintendo Switch support uses a **user-specific configuration pattern** to avoid exposing Nintendo SDK paths in version control.

##### Setup Requirements

1. **Environment Variable**
   
   Set `NINTENDO_SDK_ROOT` to your Nintendo SDK installation path.

2. **CMakeUserPresets.json**
   
   After extgen generates the project, you must create a `CMakeUserPresets.json` file (gitignored) to configure SDK-specific paths.
   
   extgen generates a template at `templates/CMakeUserPresets.json.template` with the required structure:

   ```json
   {
     "version": 6,
     "configurePresets": [
       {
         "name": "switch-paths",
         "hidden": true,
         "cacheVariables": {
           "CMAKE_C_COMPILER": {
             "type": "FILEPATH",
             "value": "$env{NINTENDO_SDK_ROOT}/Compilers/NintendoClang/bin/clang-cl.exe"
           },
           "CMAKE_CXX_COMPILER": {
             "type": "FILEPATH",
             "value": "$env{NINTENDO_SDK_ROOT}/Compilers/NintendoClang/bin/clang-cl.exe"
           },
           "NINTENDO_SDK_PROPS_PATH": "Build/VcProjectUtility/ImportNintendoSdk.props"
         }
       }
     ]
   }
   ```

3. **Build Commands**

   ```bash
   # Configure
   cmake --preset switch-debug

   # Build
   cmake --build --preset switch-debug
   ```

##### Output Files

Nintendo Switch builds produce three files that are all copied to the output folder:

* `.nro` - Nintendo Relocatable Object (executable)
* `.nrr` - Nintendo Relocatable Resource
* `.nrs` - Debug symbols

##### NDA Compliance

* extgen **does not ship any Nintendo SDK files**
* All SDK paths are configured via user-specific files (gitignored)
* The committed CMake project contains **zero** Nintendo SDK paths
* Users must provide their own Nintendo SDK installation and paths

---

## 🏗️ 8. Build System Configuration (`build`)

Controls CMake generation.

```json
"build": {
  "emitCmake": true,
  "cmake": {
    "cppStandard": 20,
    "cppExtensions": false,
    "strictWarnings": true,
    "useThirdParty": true,
    "emitPresets": true
  }
}
```

### Options

| Field            | Description                     |
| ---------------- | ------------------------------- |
| `emitCmake`      | Generate `CMakeLists.txt`       |
| `cppStandard`    | C++ standard (e.g. 17, 20)      |
| `cppExtensions`  | Allow compiler extensions       |
| `strictWarnings` | Enable strict compiler warnings |
| `useThirdParty`  | Include `third_party` directory |
| `emitPresets`    | Generate `CMakePresets.json`    |

---

## 📚 9. Extras

### Documentation

```json
"extras": {
  "docs": {
    "enabled": true,
    "outputFolder": "./docs",
    "outputFileName": "documentation.json",
    "overwrite": true
  }
}
```

Generates intermediate documentation data that can be consumed by other tools to produce final user-facing documentation.

---

## 📁 10. Path Resolution Rules

All paths:

* May be **relative or absolute**
* `root` is resolved **relative to the config file**
* All other paths are resolved **relative to `root`**
* Support environment variables
* Support `~` on Unix systems

---

## 🔄 11. Common Workflows

### Full extension generation

```bash
extgen --config config.json
```

### Update bindings only

```json
"profile": "BindingsOnly"
```

### Regenerate CMake only

```json
"profile": "BuildOnly"
```

---

## ✨ 12. Minimal Example

```json
{
  "input": "./api.gmidl",
  "root": "./",
  "profile": "Full",
  "gml": { "enabled": true },
  "targets": {
    "windows": { "enabled": true },
    "android": { "enabled": true, "mode": "jni" }
  },
  "build": { "emitCmake": true }
}
```

---

## 🧠 Final Notes

* extgen is **target-driven**, not language-driven
* C++ is emitted automatically **only when required**
* The JSON Schema is the **source of truth**
* If the schema validates, extgen will run ✅
