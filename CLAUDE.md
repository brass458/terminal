# CLAUDE.md — OpenConsole / Windows Terminal

This file provides AI assistants (and human contributors) with a concise reference for the conventions, structure, and workflows of this repository.

---

## Project Overview

This repository contains the source code for:

| Product | Description |
|---|---|
| **Windows Terminal** | A modern, feature-rich terminal application for Windows (tabs, rich text, theming, globalization) |
| **conhost.exe** (OpenConsole) | The classic Windows console host; backwards-compatible command-line infrastructure |
| **Shared components** | Renderer, VT parser/adapter, text buffer, and other reusable libraries |
| **ColorTool** | A utility for changing the console's color scheme |
| **Samples** | ConPTY sample projects (EchoCon, GUIConsole, MiniTerm) |

---

## Repository Structure

```
/
├── OpenConsole.sln          # Main Visual Studio solution
├── common.openconsole.props # Shared MSBuild property: defines $(OpenConsoleDir)
├── NuGet.Config             # NuGet package sources (public + local dep/packages)
├── .gitmodules              # Submodule declarations (dep/gsl, dep/wil)
├── dep/                     # External dependencies
│   ├── gsl/                 # Microsoft GSL (Guidelines Support Library) — submodule
│   ├── wil/                 # Windows Implementation Library — submodule
│   ├── console/             # Internal-only private SDK headers (being opened)
│   ├── DDK/                 # Public DDK files (includes TAEF test runner)
│   ├── NT/                  # DDK-derived NT structures
│   ├── telemetry/           # Private Microsoft telemetry headers
│   └── win32k/              # Private windowing headers (being phased out)
├── src/                     # All source code
│   ├── host/                # Windows console host (conhost.exe)
│   ├── cascadia/            # Windows Terminal UWP app and components
│   ├── renderer/            # Text rendering engines
│   ├── terminal/            # VT sequence parser and adapter
│   ├── interactivity/       # Platform-specific input/display abstraction
│   ├── tsf/                 # Text Services Foundation (IME support)
│   ├── propslib/            # Persistent settings (registry / LNK files)
│   ├── types/               # Shared primitive types and utilities
│   ├── server/              # Console server (driver protocol layer)
│   ├── internal/            # Internal utilities
│   └── inc/                 # Shared include files across projects
├── doc/                     # Developer documentation
├── tools/                   # Build and test scripts
├── build/                   # Additional build configuration
├── samples/                 # ConPTY sample projects
├── res/                     # Resources
└── pkg/                     # Packaging artifacts
```

### Key Source Directories

#### `src/host/`
The console host (conhost.exe / conhostv2.dll). Handles buffering, input, output, windowing, clipboard, server communication, and user preferences.

- `lib/` — Reusable static library build of the host
- `dll/` — Packages host lib as `conhostv2.dll`
- `exe/` — Packages host lib as `OpenConsole.exe` (used for dev/testing)
- `ut_host/` — Unit tests for the host
- `ft_api/` — Feature tests for API surface
- `ft_cjk/` — CJK (double-wide character) feature tests
- `ft_resize/` — Buffer resize/reflow tests
- `ft_uia/` — UI Automation tests (currently disabled)

Key host files:
| File | Purpose |
|---|---|
| `screenInfo.cpp` | Screen buffer state (dimensions, text buffer, cursor, selection) |
| `consoleInformation.cpp` | Global console application state |
| `Settings.cpp` | User preferences |
| `Input.cpp` / `inputkeyinfo.cpp` | Keyboard/mouse input handling |
| `Window.cpp` / `Windowproc.cpp` | Win32 window management and message loop |
| `clipboard.cpp` | Copy/paste |
| `cmdline.cpp` | Command-line (readline-style) handling for CMD.exe |
| `VtIo.cpp` / `VtInputThread.cpp` | Virtual Terminal I/O for ConPTY |
| `renderer/renderData.cpp` | Connects host state to the renderer |
| `Telemetry.cpp` / `Tracing.cpp` | ETW telemetry and debug tracing |

#### `src/cascadia/`
The Windows Terminal UWP application and its components:

| Project | Description |
|---|---|
| `WindowsTerminal/` | Main UWP entry point (Win32 app host) |
| `TerminalApp/` | Application logic: tabs, settings UI, key bindings, color schemes |
| `TerminalControl/` | XAML control (`TermControl`) wrapping TerminalCore |
| `TerminalCore/` | Core VT terminal logic (`Terminal.cpp`, dispatch, API) |
| `TerminalSettings/` | Settings data model |
| `TerminalConnection/` | Connection abstraction (ConhostConnection, ConptyConnection, EchoConnection) |
| `CascadiaPackage/` | MSIX packaging project |
| `UnitTests_TerminalCore/` | Unit tests for the terminal core |
| `Microsoft.UI.Xaml.Markup/` | WinUI XAML markup support |

#### `src/renderer/`
Text rendering engines:

| Directory | Description |
|---|---|
| `base/` | Engine-agnostic render coordinator (reads buffer data, dispatches draw commands) |
| `gdi/` | GDI rendering engine |
| `dx/` | DirectX/DirectWrite rendering engine |
| `vt/` | VT/xterm rendering engine (for ConPTY output) |
| `wddmcon/` | WDDM console renderer |
| `inc/` | Renderer interface definitions |

#### `src/terminal/`
VT sequence handling:

| Directory | Description |
|---|---|
| `parser/` | State machine that decodes in-band VT escape sequences character by character |
| `adapter/` | Converts parsed VT verbs into console API calls |

---

## Technology Stack

| Layer | Technology |
|---|---|
| Primary language | C++17 (Modern C++, C++ Core Guidelines) |
| UI framework | WinUI / XAML (UWP for Windows Terminal) |
| Windows Runtime | WRL / C++/WinRT (IDL-defined components) |
| Build system | MSBuild via Visual Studio solution |
| Test framework | TAEF (Test Authoring and Execution Framework) |
| Package management | NuGet + git submodules |
| Win32/NT helpers | WIL (Windows Implementation Library) |
| Guidelines support | GSL (Microsoft Guidelines Support Library) |
| Renderer | DirectWrite (DX), GDI (legacy), VT (PTY output) |

---

## Building

### Prerequisites

- Windows 10 version 1903 (build 10.0.18362.0) or later (Insider builds required at time of early development)
- Windows 10 SDK build 10.0.18362.0
- Visual Studio 2017 or 2019 with:
  - "Desktop Development with C++"
  - "Universal Windows Platform Development"
  - Individual component: "C++ (v141) Universal Windows Platform Tools"
- Developer Mode enabled in Windows Settings

### Initialize Submodules

Always run this before first build or after pulling changes that affect submodules:

```shell
git submodule update --init --recursive
```

### Build from Command Line (CMD)

```shell
# Set up build environment (run once per shell session)
.\tools\razzle.cmd

# Clean build (default: Debug)
bcz

# Incremental build
bz

# Build specific configuration
bcz dbg    # Debug
bcz rel    # Release
```

### Build from PowerShell

```powershell
Import-Module .\tools\OpenConsole.psm1
Set-MsbuildDevEnvironment

Invoke-OpenConsolebuild              # Build solution
Invoke-OpenConsolebuild /p:Config=Release  # Pass MSBuild args
```

### Build from Visual Studio

Open `OpenConsole.sln`. To run Windows Terminal, build and deploy the `CascadiaPackage` project (not `Host.EXE`).

### Configuration Types

| Type | Description |
|---|---|
| `Debug` | Default development build |
| `Release` | Optimized production build |
| `AuditMode` | Experimental: enables CppCoreCheck static analysis |

### Target Architectures

- x86
- x64 (recommended for development)
- ARM64

Build output goes to `/bin` (not checked in).

---

## Testing

### Test Framework: TAEF

Tests use TAEF (`TE.exe`), the Test Authoring and Execution Framework used across the Windows organization.

```shell
# Run a specific test binary
te.exe Console.Unit.Tests.dll

# Filter by test name (supports wildcards)
te.exe Console.Unit.Tests.dll /name:*BufferTests*

# Help
te.exe /!
```

### Test Scripts (after running razzle.cmd)

```shell
runut         # Run all unit tests
runft         # Run all feature tests
testcon       # Run all tests (unit + feature)

# Filter to specific test area
bcz dbg && runut /name:*MouseInputTest*
```

### PowerShell

```powershell
Invoke-OpenConsoleTests               # Unit tests (default)
Invoke-OpenConsoleTests -FT           # Feature tests
```

### Test Organization

Tests live alongside the code they test:

| Pattern | Description |
|---|---|
| `ut_<project>/` | Unit tests for a project (e.g., `src/host/ut_host/`) |
| `ft_<area>/` | Feature/integration tests (e.g., `src/host/ft_api/`) |
| `UnitTests_<component>/` | Cascadia component unit tests |

### Pre-PR Test Workflow

```shell
bcz                   # Build
opencon               # Launch built OpenConsole
testcon               # Run all tests inside the new console window
```

All tests must pass (green) before submitting a pull request.

---

## Launching / Debugging

```shell
opencon           # Launch OpenConsole.exe (cmd.exe by default)
openbash          # Launch OpenConsole with bash (WSL)
openps            # Launch OpenConsole with PowerShell
```

PowerShell equivalents:
```powershell
Start-OpenConsole     # x64 by default
Debug-OpenConsole     # Attach debugger
```

### Debugging Windows Terminal in Visual Studio

1. Right-click `CascadiaPackage` in Solution Explorer → Properties
2. Change "Application process" and "Background task process" from "Mixed" to **"Native Only"**

---

## Code Style and Conventions

### Philosophy

1. **Follow existing style** when inserting into existing classes/functions.
2. **Use Modern C++** for new code or refactored areas — reference the [C++ Core Guidelines](https://github.com/isocpp/CppCoreGuidelines).
3. **Use WIL** for all Win32/NT/COM API interaction (smart pointers, result handlers).

### Error Handling

- **Prefer `HRESULT`** as a return code; avoid `NTSTATUS` in new code.
- Functions that always succeed should **not return a status code**.
- Functions that return a status code must be marked `noexcept` and carry `[[nodiscard]]`.
- **Exceptions must not leak** from new code into old code.
- Encapsulate all exception-throwing behavior within implementing classes.
- Use `wil::unique_ptr` (non-throwing) and `RETURN_IF_*` macros instead of try/catch in code that interfaces with the old codebase.

### WIL Patterns

```cpp
// Preferred: use WIL smart handles
wil::unique_handle hFile{ CreateFile(...) };

// Preferred: use WIL result macros (no raw HRESULT checking)
RETURN_IF_WIN32_BOOL_FALSE(DuplicateHandle(...));
LOG_IF_WIN32_ERROR(SomeFallibleApi());

// Non-throwing unique_ptr
auto p = wil::make_unique_nothrow<MyClass>();
```

### Naming Conventions

| Item | Convention |
|---|---|
| Public member functions | `PascalCase` |
| Private member functions | `_PascalCase` (leading underscore) |
| Private member variables | `_camelCase` (leading underscore) |
| Public member variables | `camelCase` |
| Interfaces | `I` prefix (e.g., `ITerminalApi`) |
| IDL files | Match the interface/class name |

### File Organization

- Place interfaces in an `inc/` folder within the appropriate project directory.
- Package new ideas/components into libraries with well-defined interfaces.
- New code should go into classes; refactor existing code into classes when extending it.
- Each project should have `ut_<name>/` unit tests and, where relevant, `ft_<name>/` feature tests.
- Structure related libraries together (e.g., `terminal/parser` and `terminal/adapter`).
- Build scripts live in subdirectories named after their output type (`/dll`, `/exe`, `/lib`).

### Precompiled Headers

Each project uses a `pch.h` / `pch.cpp` pair for precompiled headers. Always include `pch.h` as the first include in `.cpp` files within those projects.

### IDL / WinRT Components

Windows Terminal components are defined with `.idl` files (WinRT IDL). Run the C++/WinRT compiler (`cppwinrt.exe`) to generate projection headers. Changes to `.idl` files require corresponding updates to `.cpp`/`.h` implementation files.

---

## Git Conventions

### Branch Naming

| Branch | Purpose |
|---|---|
| `master` | Main integration branch |
| `dev/main` | Historical internal master (OS sync target) |
| `dev/<alias>/<feature>` | Personal feature branches (CI auto-builds on `dev/` prefix) |
| `inbox` | Syncs to the internal OS repository via Git2Git |

> Branches prefixed with `dev/` are automatically built by CI (x86 and amd64) and tests are run.

### Commit and PR Guidelines

- File a GitHub issue and discuss the approach **before** starting significant feature work.
- All PRs are subject to the same quality bar as internal Microsoft contributions (quality, coding standards, performance, globalization, accessibility, compatibility).
- Use the PR template (`.github/PULL_REQUEST_TEMPLATE.md`):
  - Summary
  - References to related issues
  - PR checklist (closes issue, CLA signed, tests added/passed, docs updated)
  - Detailed description

### Code Submission to OS Repo

1. Merge PR into `master` (squash preferred).
2. Cherry-pick to `inbox` branch.
3. Git2Git tool replicates to the internal OS repo automatically (creates PR under `miniksa` alias).
4. Approve and complete the internal OS repo PR.
5. Verify the OS branch builds successfully.

If cherry-pick to `inbox` fails:
1. Create a new branch from `inbox`.
2. Manually cherry-pick commits.
3. Resolve conflicts, push, create a new PR to `inbox`.

---

## Dependency Management

### Git Submodules

| Submodule | Path | Purpose |
|---|---|---|
| Microsoft GSL | `dep/gsl` | Guidelines Support Library (span, gsl::narrow, etc.) |
| Microsoft WIL | `dep/wil` | Windows Implementation Library (smart handles, result macros) |

Update with:
```shell
git submodule update --init --recursive
```

### NuGet

Packages are restored automatically by MSBuild. Configuration in `NuGet.Config`:
- Public feed: `nuget.org`
- Local feed: `dep/packages/` (for packages not on public feeds)
- Packages restore to `packages/` (gitignored)

---

## CI/CD

- Azure DevOps pipeline (see badge in README linking to `ms/Terminal` build definition 136).
- Automatically builds `dev/`-prefixed branches (x86 + amd64).
- Runs unit tests and feature tests on each build.
- `inbox` branch triggers Git2Git replication to the internal Windows OS repository.

---

## Documentation

All documentation is in `./doc/`:

| File | Topic |
|---|---|
| `doc/ORGANIZATION.md` | Code organization rules and directory overview |
| `doc/STYLE.md` | C++ coding style guidelines |
| `doc/EXCEPTIONS.md` | Rules for using exceptions in the mixed legacy/modern codebase |
| `doc/WIL.md` | How to use the Windows Implementation Library |
| `doc/building.md` | Build instructions |
| `doc/Debugging.md` | Debugging tips |
| `doc/TAEF.md` | TAEF test framework overview |
| `doc/submitting_code.md` | Branch strategy and OS repo submission process |
| `doc/AddASetting.md` | How to add a new setting |
| `doc/ConsoleHostSettings.md` | Console host settings reference |
| `doc/cascadia/` | Windows Terminal feature specs (keybindings, settings) |

---

## Key Interfaces

| Interface | Location | Purpose |
|---|---|---|
| `ITerminalApi` | `src/cascadia/TerminalCore/ITerminalApi.hpp` | Terminal state mutations from VT dispatch |
| `ITerminalInput` | `src/cascadia/TerminalCore/ITerminalInput.hpp` | Terminal input from TerminalControl |
| `ITerminalConnection` | `src/cascadia/TerminalConnection/ITerminalConnection.idl` | Abstraction over conhost/ConPTY/echo connections |
| `IRenderEngine` | `src/renderer/inc/` | Rendering backend interface |
| `IIoProvider` | `src/host/IIoProvider.hpp` | I/O abstraction for the host |
| `ApiRoutines` | `src/host/ApiRoutines.h` | Console API implementation table |

---

## Common Pitfalls

1. **Don't run `WindowsTerminal.exe` directly** — it must be installed as a package. Build and deploy `CascadiaPackage` from Visual Studio.
2. **Build for the correct architecture** — if on a 64-bit machine, set Solution Platform to x64.
3. **Initialize submodules** — missing `dep/gsl` or `dep/wil` causes build failures.
4. **Exception safety** — never let exceptions cross the boundary between new and old code. Use WIL macros and `noexcept` boundaries.
5. **HRESULT, not NTSTATUS** — new code should return `HRESULT`; avoid adding new `NTSTATUS` return paths.
6. **Native-only debugging** — change `CascadiaPackage` debugger settings to "Native Only" to hit breakpoints.
