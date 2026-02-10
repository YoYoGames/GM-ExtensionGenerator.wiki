# extgen - Building extgen 🛠️

extgen is a **C#/.NET** console tool. To build it you only need **.NET 9 SDK**.

---

## ✅ Requirements

* **.NET SDK 9.x**

  * Verify install:

    ```bash
    dotnet --version
    ```

---

## 🚀 Build (Release)

From the repository root (or the folder containing the `.sln` / `.csproj`):

```bash
dotnet restore
dotnet build -c Release
```

---

## ▶️ Run locally

```bash
dotnet run -c Release -- --help
```

Example:

```bash
dotnet run -c Release -- --config ./config.json
```

---

## 📦 Publish (self-contained binaries)

Publishing creates a distributable output folder under `./publish`.

### Windows (x64)

```bash
dotnet publish -c Release -r win-x64 --self-contained true -o ./publish/win-x64
```

### macOS (Apple Silicon)

```bash
dotnet publish -c Release -r osx-arm64 --self-contained true -o ./publish/osx-arm64
```

### macOS (Intel)

```bash
dotnet publish -c Release -r osx-x64 --self-contained true -o ./publish/osx-x64
```

### Linux (x64)

```bash
dotnet publish -c Release -r linux-x64 --self-contained true -o ./publish/linux-x64
```

> 📝 If you prefer a smaller output and you’re okay requiring users to install .NET 9, set `--self-contained false`.

---

## ✅ Quick sanity check

After build/publish, run:

```bash
extgen --help
```

Or:

```bash
extgen --init ./test_project
```

You should see `config.json` + `extgen.schema.json` generated in the folder.

---


## 🧩 Building with Visual Studio

extgen can be built directly from **Visual Studio** on Windows.

### Requirements

* **Visual Studio 2022** (or newer)
* **.NET 9 SDK** installed
* Workloads:

  * ✔️ **.NET desktop development**

### Steps

1. Open the solution file (`extgen.sln`) in Visual Studio
2. Select configuration:

   * `Release` (recommended) or `Debug`
3. Select platform:

   * `Any CPU`
4. Build:

   * `Build → Build Solution`
   * or press **Ctrl + Shift + B**

The output binaries will appear under:

```
bin/Release/net9.0/
```

You can also run the tool directly from Visual Studio:

* Set `extgen` as the startup project
* Press **F5** or **Ctrl + F5**
* Add command-line arguments in **Project → Properties → Debug**

---

## 🧩 Building with Visual Studio Code

Visual Studio Code is fully supported and works great cross-platform.

### Requirements

* **VS Code**
* **.NET 9 SDK**
* VS Code extensions:

  * 🧩 **C# Dev Kit** (recommended)
  * 🧩 **.NET Install Tool** (optional but helpful)

### Steps

1. Open the repository folder in VS Code
2. Open a terminal (`Ctrl + ``)
3. Run:

```bash
dotnet restore
dotnet build -c Release
```

To run:

```bash
dotnet run -- --help
```

### 🐞 Debugging in VS Code

* Open `Program.cs`
* Set a breakpoint
* Press **F5**
* VS Code will auto-generate a `.vscode/launch.json` on first run

You can pass arguments by editing:

```json
"args": ["--config", "./config.json"]
```

---

## 🌍 Cross-Platform Notes

* The same project builds on **Windows**, **macOS**, and **Linux**
* No platform-specific code is required to build extgen itself
* Console SDKs are **not required** to build extgen — only to build the generated CMake projects

---

## ✨ Summary

* ✅ CLI build: `dotnet build`
* ✅ Visual Studio: open `.sln` and build
* ✅ VS Code: build & debug via `dotnet`
* ✅ Single dependency: **.NET 9**

extgen is intentionally boring to build — so you can focus on generating cool stuff 😄

