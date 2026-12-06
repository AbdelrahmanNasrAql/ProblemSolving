# VS Code C++ & Problem Solving Setup

This workspace (`c:\Users\dev03\Desktop\Learning\ProblemSolving`) is configured specifically for **C++ competitive programming and problem solving** with a **CLion-like theme and workflow**. All editor, compiler, debugger, and snippet settings are **scoped to this folder** via `.vscode/`—no global VS Code profile or global user settings were modified.

---

## 1. Installed VS Code Extensions

The following extensions were installed via the `code` CLI:

| Extension ID | Version | Purpose |
| :--- | :--- | :--- |
| `ms-vscode.cpptools` | `1.35.6` | Microsoft C/C++ IntelliSense, code navigation, and `gdb` debugging |
| `Anan.jetbrains-darcula-theme` | `1.3.6` | CLion / JetBrains Darcula color theme |
| `usernamehw.errorlens` | `3.30.0` | Inline compiler errors and warnings at the end of lines |
| `divyanshuagrawal.competitive-programming-helper` | `2026.11.1795106943` | Competitive Programming Helper (CPH) for running and diffing test cases |

---

## 2. Workspace Configuration Files (`.vscode/`)

### `.vscode/settings.json`
Configures the CLion-like appearance, C++ defaults, and CPH compiler settings for this folder only:
- **`"workbench.colorTheme": "JetBrains Darcula Theme"`** — Applies the Darcula color palette.
- **`"editor.semanticHighlighting.enabled": true`** — Enables C++ semantic token coloring (distinct colors for types, namespaces, local variables, parameters, and macros, similar to CLion).
- **`"editor.fontFamily": "'JetBrains Mono', 'Cascadia Code', Consolas, 'Courier New', monospace"`** & **`"editor.fontLigatures": true`** — Uses JetBrains Mono if installed on your system, falling back to Cascadia Code / Consolas.
- **`"editor.tabSize": 4`** & **`"editor.insertSpaces": true`** — 4-space indentation.
- **`"C_Cpp.default.cppStandard": "c++20"`** — Sets C++20 as the default standard.
- **`"C_Cpp.clang_format_fallbackStyle": "{ BasedOnStyle: LLVM, IndentWidth: 4 }"`** — 4-space formatting fallback.
- **`"cph.language.cpp.Command": "C:/msys64/ucrt64/bin/g++.exe"`** & **`"cph.language.cpp.Args": "-std=c++20 -Wall -Wextra -Wshadow -O2 -DLOCAL"`** — Configures CPH to compile with C++20, warnings enabled, `-O2` optimization, and `-DLOCAL`.

### `.vscode/c_cpp_properties.json`
Configures C/C++ IntelliSense (`Win32 (MSYS2 UCRT64)`):
- **`compilerPath`**: `C:/msys64/ucrt64/bin/g++.exe` (resolves `<bits/stdc++.h>` and standard library headers).
- **`cStandard`**: `c17`, **`cppStandard`**: `c++20`
- **`intelliSenseMode`**: `windows-gcc-x64`
- **`defines`**: `_DEBUG`, `UNICODE`, `_UNICODE`, `LOCAL`

### `.vscode/tasks.json`
Defines the default build task (**`Ctrl+Shift+B`**):
- **Label**: `C/C++: g++ build active file`
- **Command**: `C:/msys64/ucrt64/bin/g++.exe`
- **Flags**:
  - `-fdiagnostics-color=always` — Colored compiler diagnostics
  - `-std=c++20` — C++20 standard
  - `-Wall -Wextra -Wshadow` — Extra warnings to catch common bugs
  - `-g` — Debug symbols for `gdb`
  - `-DLOCAL` — Defines `LOCAL` for local-only debug output
- **Output**: `${fileDirname}\${fileBasenameNoExtension}.exe`

### `.vscode/launch.json`
Defines the `gdb` debug configuration (**`F5`**):
- **Name**: `Debug active C++ file (gdb)`
- **Type**: `cppdbg` (`MIMode`: `gdb`, `miDebuggerPath`: `C:/msys64/ucrt64/bin/gdb.exe`)
- **Pre-launch task**: Automatically runs `C/C++: g++ build active file` before debugging
- **Console**: Uses the VS Code integrated terminal (`externalConsole: false`)
- **GDB setup**: Enables STL container pretty-printing (`-enable-pretty-printing`) and Intel disassembly flavor

### `.vscode/ProblemSolving.code-snippets`
Adds a workspace-scoped C++ snippet with prefix **`cp`**:
- Includes `<bits/stdc++.h>` and `using namespace std;`
- Defines `#ifdef LOCAL` `dbg(x)` macro (prints variable name and value to `cerr` locally, compiles to nothing on online judges)
- Includes `solve()` and `main()` with fast I/O (`ios::sync_with_stdio(false); cin.tie(nullptr);`)

---

## 3. Compiler & Debugger (Installed & Verified)

- **MSYS2** installed at `C:\msys64`
- **Compiler**: `g++.exe (Rev7, Built by MSYS2 project) 16.2.0` (`mingw-w64-ucrt-x86_64-gcc`)
- **Debugger**: `GNU gdb (GDB) 18.1` (`mingw-w64-ucrt-x86_64-gdb`)
- **User `PATH`**: `C:\msys64\ucrt64\bin` added to Windows User `PATH`

> [!IMPORTANT]
> **Portable Config Across Devices:** `.vscode/` (`settings.json`, `tasks.json`, `launch.json`, `c_cpp_properties.json`) uses `g++`, `gdb`, and `${workspaceFolder}` instead of hardcoded full paths. When cloning this repo onto **any new device**, you **must** make sure `g++` and `gdb` are installed and added to that machine's `PATH` (verify with `g++ --version` and `gdb --version`), otherwise building, CPH, IntelliSense, and `F5` debugging will fail.

---

## 4. Quick Workflow Guide

1. **Create a solution file**: e.g., `A.cpp` inside `ProblemSolving`.
2. **Insert template**: Type `cp` and press `Tab`.
3. **Run test cases (CPH)**: Open the CPH sidebar icon (or press `Ctrl+Alt+B`), add sample inputs/outputs, and click **Run All**. *(Optional: install the **Competitive Companion** browser extension to auto-import problems from Codeforces, AtCoder, CSES, etc.)*
4. **Build manually**: Press `Ctrl+Shift+B`.
5. **Debug**: Set breakpoints by clicking left of a line number and press **`F5`**.
