<div align="center">
  <img src="./assets/hero.svg" width="100%" alt="MOD-IT — Android reverse engineering, engineered for Windows." />
  <img src="./assets/marquee.svg" width="100%" alt="Windows Native / APK Service / SDK Manager / Source Maker / Process Runner / Tool Paths" />
</div>

<br />

<p align="center">
  <a href="#01--overview"><strong>01&nbsp;OVERVIEW</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#02--architecture"><strong>02&nbsp;ARCHITECTURE</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#03--modules"><strong>03&nbsp;MODULES</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#04--build"><strong>04&nbsp;BUILD</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#05--contribute"><strong>05&nbsp;CONTRIBUTE</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/iciiwhite/Mod-It/issues"><strong>ISSUES</strong></a>
</p>

<br />

<img src="./assets/divider.svg" width="100%" alt="" />

<a id="01--overview"></a>

## 01 / OVERVIEW

**Mod-It** is a Windows desktop utility built in C# / .NET for Android reverse engineering workflows. It consolidates the desktop interface, SDK management, tool path resolution, subprocess execution, APK handling, and source generation into a single structured project.

No unnecessary abstraction layers. Direct local tooling. Fork it, extend the pipeline, and shape it around your workflow.

<br />

<div align="center">
  <img src="./assets/specs.svg" width="100%" alt="Specifications — Windows, C# / .NET, Android RE, One-Step Build" />
</div>

<br />

<img src="./assets/divider.svg" width="100%" alt="" />

<a id="02--architecture"></a>

## 02 / ARCHITECTURE

Every task follows a linear desktop pipeline from the Windows interface through environment resolution and process execution to generated output.

<br />

<div align="center">
  <img src="./assets/pipeline.svg" width="100%" alt="Execution Architecture — Entry and UI, Environment, Execution, Source Output" />
</div>

<br />

<img src="./assets/divider.svg" width="100%" alt="" />

<a id="03--modules"></a>

## 03 / MODULES

| Index | Path | Role |
| :--- | :--- | :--- |
| `01` | `Program.cs` | Application entry point and startup routine |
| `02` | `ManForm.cs` | Primary Windows desktop interface |
| `03` | `ApkService.cs` | Core APK workflow service |
| `04` | `SdkManager.cs` | Android SDK detection and management |
| `05` | `SourceMaker.cs` | Source generation and artifact output |
| `06` | `ProcessRunner.cs` | Subprocess execution and command orchestration |
| `07` | `ToolPaths.cs` | Path resolution for bundled or local binaries |
| `08` | `Tools/` | External toolchain directory |
| `09` | `ModIt.csproj` | .NET project configuration |
| `10` | `build.bat` | One-step Windows build script |

<br />

<img src="./assets/divider.svg" width="100%" alt="" />

<a id="04--build"></a>

## 04 / BUILD

### Requirements

- Windows 10 or Windows 11
- .NET SDK compatible with `ModIt.csproj`
- Android tooling configured under `Tools/` or accessible through `SdkManager.cs`

### Clone

```bash
git clone https://github.com/iciiwhite/Mod-It.git
cd Mod-It
```

### Option A — Build Script

```bat
build.bat
```

### Option B — .NET CLI

```bash
dotnet build ModIt.csproj -c Release
```

### Repository Layout

```text
Mod-It/
├── Tools/             External reverse engineering binaries
├── ApkService.cs      APK service operations
├── ManForm.cs         Main desktop form
├── ModIt.csproj       Project manifest
├── ProcessRunner.cs   External process wrapper
├── Program.cs         Entry point
├── SdkManager.cs      Android SDK manager
├── SourceMaker.cs     Source output generator
├── ToolPaths.cs       Tool path resolver
├── build.bat          Windows build automation
└── README.md          Project specification
```

<br />

<img src="./assets/divider.svg" width="100%" alt="" />

<a id="05--contribute"></a>

## 05 / CONTRIBUTE

Contributions, tool integrations, UI refinements, and bug reports are welcome.

1. Fork [`iciiwhite/Mod-It`](https://github.com/iciiwhite/Mod-It).
2. Create a focused branch (`git checkout -b feat/your-change`).
3. Keep changes clean and consistent with the existing C# module layout.
4. Open a pull request describing the modification and how you verified it on Windows.

---

### LICENSE

No `LICENSE` file is currently present in this repository. Add a license file to clarify usage, modification, and redistribution terms for forks and contributors.

<br />

<div align="center">
  <img src="./assets/footer.svg" width="100%" alt="MOD-IT — Fork it. Inspect it. Build it." />
</div>

<p align="center">
  <a href="https://github.com/iciiwhite/Mod-It">REPOSITORY</a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/iciiwhite/Mod-It/fork">FORK</a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/iciiwhite/Mod-It/issues">REPORT ISSUE</a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/iciiwhite">ICIIWHITE</a>
</p>
