
# extgen - Architecture & Developer Documentation

This document explains the internal architecture of **extgen**, a schema-driven, multi-platform code generation tool for GameMaker extensions.

It is intended for:

* Contributors extending the generator
* Maintainers reviewing or refactoring core systems
* Advanced users embedding extgen in larger build pipelines

---

## Table of Contents

1. [High-Level Architecture](#high-level-architecture)
2. [Execution Flow](#execution-flow)
3. [Core Domains](#core-domains)
   * [App Layer](#1-app-layer-extgenapp)
   * [Configuration & Schema](#2-configuration--schema-extgenmodelsconfig)
   * [Planning & Validation](#3-planning--validation-emitterplan)
   * [Emitters](#4-emitters-extgenemitters)
4. [Emitter Architecture](#emitter-architecture)
5. [Target-Driven Design](#target-driven-design)
6. [Configuration → Settings Mapping](#configuration--settings-mapping)
7. [Schema Generation & Patching](#schema-generation--patching)
8. [Adding a New Target](#-adding-a-new-target)
9. [Adding a New Emitter](#-adding-a-new-emitter)
10. [Design Principles](#design-principles)

---

## High-Level Architecture

At a high level, **extgen** follows a strict pipeline:

```
Config (JSON + Schema)
        ↓
Validation & Planning
        ↓
Emitter Selection
        ↓
IR → Code Emission
        ↓
Build System Emission (CMake)
```

Key characteristics:

* **Schema-first**: All configuration is validated and documented via JSON Schema
* **Target-driven**: Platforms determine what code is generated
* **Stateless emitters**: Emitters are pure functions over IR + settings
* **Explicit planning**: All decisions are resolved before emission begins

---

## Execution Flow

### Entry Point

```
Program.cs
```

Responsibilities:

* Parse CLI arguments
* Print tool version
* Route to either:

  * `--init` → project initialization
  * `--config` → code generation

No business logic lives here.

---

### Runtime Flow

```
Program
 ├─ ConfigSchemaService
 ├─ ProjectInitializer (optional)
 └─ CodegenRunner
      ├─ Load & patch config
      ├─ Validate schema
      ├─ Load GMIDL → IR
      ├─ Build EmitterPlan
      ├─ Create Emitters
      └─ Execute Emitters
```

---

## Core Domains

### 1. App Layer (`extgen.App`)

**Purpose:** Orchestration only.

Key classes:

* `CodegenRunner`
* `ProjectInitializer`
* `ConfigSchemaService`

These classes:

* Do **not** generate code
* Do **not** contain platform logic
* Do **not** know about CMake internals

They exist to **coordinate subsystems**, not implement them.

---

### 2. Configuration & Schema (`extgen.Models.Config`)

This is the **source of truth** for extgen.

Key concepts:

* Strongly-typed configuration models
* Fully auto-generated JSON Schema
* Backwards-safe schema patching

#### Structure

```
Models/Config
 ├─ ExtGenConfig
 ├─ Targets/
 │   ├─ WindowsTargetConfig
 │   ├─ AndroidTargetConfig
 │   ├─ IosTargetConfig
 │   └─ ...
 ├─ Build/
 └─ Extras/
```

Important rules:

* **Config types describe intent**
* They are *not* optimized for emitters
* They mirror schema 1:1

---

### 3. Planning & Validation (`EmitterPlan`)

This is one of the most important architectural pieces.

**EmitterPlan answers questions like:**

* Do we need C++ at all?
* Are bindings allowed?
* Which targets are enabled?
* Is this configuration logically valid?

All conditional logic lives here.

```csharp
NeedsCpp
AllowBindings
AllowBuild
AndroidMode
IosMode
```

Emitters **never re-decide** these things.

> 🧠 Think of `EmitterPlan` as the compiler frontend, and emitters as backend passes.

---

### 4. Emitters (`extgen.Emitters`)

Emitters convert **IR → files**.

They are:

* Stateless
* Deterministic
* Side-effect limited to file output

Structure:

```
Emitters/
 ├─ Cpp/
 ├─ Gml/
 ├─ Android/
 │   ├─ Java
 │   ├─ Kotlin
 │   └─ Jni
 ├─ AppleMobile/
 │   ├─ Objc
 │   ├─ Swift
 │   └─ ObjcNative
 ├─ Cmake/
 └─ Doc/
```

Each emitter:

* Accepts an **EmitterSettings** object
* Emits files based on IR
* Does not read config directly

---

## Emitter Architecture

Each emitter follows the same contract:

```csharp
interface IIrEmitter
{
    void Emit(IrCompilation ir, string outputDir);
}
```

### Why this matters

* Emitters can be unit tested in isolation
* Emitters can be reordered safely
* Emitters do not depend on CLI or config formats

---

## Target-Driven Design

extgen is **not language-driven**.

❌ Bad mental model:

> “Enable C++, enable GML, enable iOS”

✅ Correct model:

> “I am targeting iOS in native mode, therefore I need C++, ObjC glue, and CMake support.”

Targets decide:

* Which emitters run
* Which languages are required
* Which build artifacts exist

This avoids invalid states like:

* “Swift enabled without iOS”
* “JNI enabled without Android”

---

## Configuration → Settings Mapping

You correctly identified that enforcing a generic interface like:

```csharp
IFromConfig<TSettings, TConfig>
```

was **conceptually wrong**.

### Final Design (Correct)

* **Config models** live in `Models.Config`
* **EmitterSettings** live near emitters
* Mapping happens in **explicit mappers**

Example:

```csharp
AndroidEmitterSettings.ToSettings(AndroidTargetConfig cfg)
```

Why this is correct:

* No magic interfaces
* No reflection
* No enforced coupling
* Easy to debug
* Easy to change

> Mapping is orchestration logic, not domain logic.

---

## Schema Generation & Patching

### Schema Generation

Schema is generated directly from `ExtGenConfig`:

```csharp
JsonSerializerOptions.Default.GetJsonSchemaAsNode(typeof(ExtGenConfig))
```

This guarantees:

* Schema is always up-to-date
* No hand-maintained schema drift

---

### Schema Patching

When running with `--config`:

* Schema is rewritten next to config
* `$schema` is injected or updated
* Unknown JSON properties are preserved

This enables:

* Editor auto-completion
* Safe upgrades
* Forward compatibility

---

## 🚀 Adding a New Target

Example: Adding `VisionOS`

Steps:

1. Add `VisionOsTargetConfig`
2. Extend `ExtGenConfig.Targets`
3. Update `EmitterPlan`
4. Add emitter (if needed)
5. Extend CMakeEmitter for presets

No existing emitter needs to change unless it supports the new target.

---

## 🧩 Adding a New Emitter

Example: Adding `Rust` bindings

1. Create `RustEmitterSettings`
2. Create `RustEmitter : IIrEmitter`
3. Map from config → settings
4. Register in `CodegenRunner`

Emitters never talk to each other.

---

## Design Principles

### 1. No Implicit Behavior

Everything is explicit:

* No “magic” enabling
* No inferred side effects

---

### 2. Target > Language

Targets decide languages, not the other way around.

---

### 3. Schema Is the Contract

If it’s not in the schema, it’s not supported.

---

### 4. Emitters Are Dumb (On Purpose)

All intelligence lives in:

* Planning
* Validation
* Configuration

---

### 5. Production-Grade First

This is not a script.
It is a compiler-style toolchain.

