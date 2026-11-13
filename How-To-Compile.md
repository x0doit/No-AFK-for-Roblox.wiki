[Русский](Сборка-из-исходников) · **English**

No AFK is a native Win32 program written in C++ with WinAPI and GDI+. It uses no third-party libraries or package managers: everything it needs comes with Visual Studio 2022.

## Requirements

| What | Details |
|---|---|
| Visual Studio 2022 | with the **Desktop development with C++** workload, which brings the MSVC toolset v143 |
| Windows SDK | any recent Windows 10/11 SDK; the project uses the newest one installed |
| OS | Windows 10 or 11, 64-bit |

## Get the source

```bat
git clone https://github.com/x0doit/No-AFK-for-Roblox.git
```

Or download the ZIP from the [repository page](https://github.com/x0doit/No-AFK-for-Roblox) (**Code** → **Download ZIP**).

## Build from the command line

Open **Developer PowerShell for VS 2022** (or the Developer Command Prompt), go to the folder with `AntiAFK-RBX.sln` and run:

```bat
MSBuild AntiAFK-RBX.sln /p:Configuration=Release /p:Platform=x64 /p:PlatformToolset=v143
```

The result is `x64\Release\NoAFK.exe`. The project's `TargetName` is `NoAFK`, which is why the exe isn't named after the solution.

Why `/p:PlatformToolset=v143`: the project file asks for toolset v145, which comes with Visual Studio 2026. The flag builds with the VS 2022 toolset instead and leaves the project file untouched. Without it, VS 2022 stops with error `MSB8020` because it can't find the v145 build tools.

## Build in the Visual Studio IDE

1. Open `AntiAFK-RBX.sln`, the solution, not the `.cpp` file on its own.
2. Choose **Release** and **x64** in the toolbar. The project has only `Debug|x64` and `Release|x64`.
3. Switch the toolset to v143: **Project** → **Properties** → **General** → **Platform Toolset**. This edits `AntiAFK-RBX.vcxproj`; the command line above avoids that.
4. **Build** → **Build Solution** (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>). Release goes to `x64\Release\NoAFK.exe`, Debug to `x64\Debug\NoAFK.exe`.

The first build takes a while: all the code is one large `.cpp` file compiled with optimizations.

## The UTF-8 BOM check

Before compiling, the project runs a check on its source files: `AntiAFK-RBX.cpp`, `Localization.h`, `resource.h` and `AntiAFK-RBX.rc`. If any of them isn't saved as UTF-8 **with BOM**, the build stops with:

```
Encoding check failed: 1 source file(s) are not UTF-8 with BOM.
```

followed by the paths of the offending files.

The reason: the code contains non-ASCII text such as the Russian interface strings and symbols like •. The compiler reads a file as UTF-8 only when it starts with a BOM; otherwise it uses the Windows code page and that text breaks.

To fix it, save the file again as UTF-8 with BOM:

- Visual Studio: **File** → **Save As**, the arrow next to **Save** → **Save with Encoding** → **Unicode (UTF-8 with signature) - Codepage 65001**.
- VS Code: click the encoding in the status bar → **Save with Encoding** → **UTF-8 with BOM**.

`AntiAFK-RBX.vcxproj` is stored with a BOM too. Keep it that way if you edit it.

## Running your build

- Release builds use the shared Visual C++ runtime. On a PC without Visual Studio, install the [Visual C++ Redistributable x64](https://aka.ms/vc14/vc_redist.x64.exe); otherwise Windows reports that `MSVCP140.dll`, `VCRUNTIME140.dll` or `VCRUNTIME140_1.dll` is missing.
- Your build shares settings and macros with any installed No AFK (`HKCU\Software\Agzes\AntiAFK-RBX`, `%APPDATA%\AntiAFK-RBX`), and only one copy can run at a time. Quit the other copy first (tray → **Exit**).
- SmartScreen or an antivirus may warn about an unsigned exe you built yourself. That's expected.

## Project facts

| | |
|---|---|
| Language | C++20, C17 |
| Character set | Unicode |
| Subsystem | Windows (`WinMain`) |
| Code | `AntiAFK-RBX.cpp` (the whole program), `Localization.h` (English → Russian strings) |
| Resources | `AntiAFK-RBX.rc`, `resource.h` and the icons in `Resources\` |
| Libraries | linked with `#pragma comment(lib, ...)`: psapi, dwmapi, winmm, Gdiplus, WinInet, Comdlg32, msimg32 |

## Adding interface text

Interface strings stay in English in `AntiAFK-RBX.cpp`, wrapped in `TR(L"...")`. For each new string, add a pair `{ L"English", L"Русский" }` to `Localization.h`. The English part must match the literal exactly; a string without a pair shows up in English in the Russian interface.

See also: [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting)
