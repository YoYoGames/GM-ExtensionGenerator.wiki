
# extgen - GameMaker Extension Code Generator

extgen is a schema-driven code generator for GameMaker native extensions.

From a single GMIDL input file, extgen generates:

- GML bindings (plus optional runtime helpers)
- Native glue code for multiple platforms (Android / iOS / tvOS / consoles)
- A complete CMake project and presets
- Optional documentation output for downstream tooling
- NDA-compliant console configurations (user-specific SDK paths, gitignored)

The goal is a single source of truth that produces consistent, repeatable extension output across all targets.

---

## Quick Start

### 1) Initialize a project folder

```bash
extgen --init ./my-extension
```

This creates:

- `config.json`
- `extgen.schema.json`

### 2) Edit `config.json`

Set your GMIDL input (`input`), output root (`root`), desired targets (`targets.*`), and build emission (`build.emitCmake`).

### 3) Generate

```bash
extgen --config ./my-extension/config.json
```

---

## Wiki Navigation

### Getting Started

- **[User Manual](user_cli_docs)** - running extgen, configuring targets, all schema options
- **[GMIDL Introduction](user_gmidl_docs)** - declaring functions, classes, and enums
- **[Implementation Workflow](user_impl_workflow)** - recommended workflows for each target
- **[Console Setup](console_setup)** - SDK configuration for Switch, PS4, and PS5
- **[Migrating a Legacy Extension](user_migration_guide)** - moving an extension made in the IDE's extension editor to extgen, with an old-vs-new comparison and a multi-platform example

### Development

- **[Architecture / Developer Docs](dev_tech_docs)** - project structure, emitters, pipeline, contribution guide
- **[Building extgen](dev_build_docs)** - building from CLI, Visual Studio, or VS Code

---

## Key Concepts

### Schema-driven configuration

`config.json` is validated via `extgen.schema.json`. If the schema validates, extgen will run.

### Target-driven output

extgen is target-driven, not language-toggle driven. Enabling a target (such as Windows or iOS) automatically implies the correct underlying emitters - C++ where required, platform glue where needed.

### Profiles

Profiles control what categories of output are generated:

- **Full** - bindings + native glue + build system
- **BindingsOnly** - only bindings (no native/build output)
- **BuildOnly** - only build system (CMake / presets)

---

## Need Help?

- For usage: start with the **[User Manual](user_cli_docs)**
- For contributing: start with **[Architecture / Developer Docs](dev_tech_docs)**
- For building the tool: see **[Building extgen](dev_build_docs)**
