<div align="center">
<h1>YogaDNS Chinese Localizer</h1>
<p>Resource-level Simplified Chinese localization for YogaDNS: extract menus/dialogs/strings, translate, and emit a separate localized EXE</p>
<img alt=".NET" src="https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white"> <img alt="WPF" src="https://img.shields.io/badge/UI-WPF-512BD4"> <img alt="Resource%20Hacker" src="https://img.shields.io/badge/Tool-Resource%20Hacker-8A2BE2"> <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6?logo=windows&logoColor=white"> <img alt="License" src="https://img.shields.io/badge/License-Not%20Provided-lightgrey">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | 🇺🇸 <a href="./README.en.md">English</a>
</p>

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [API Reference](#api-reference)
- [Placement and Restore](#placement-and-restore)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

## Introduction

**YogaDNS Chinese Localizer** is a community localization tool for [YogaDNS](https://www.yogadns.com/) on Windows. It extracts `MENU`, `DIALOG` and `STRINGTABLE` text from the PE resources of `YogaDNS.exe`, reuses built-in or imported translations, compiles Simplified Chinese resources, and writes them with language ID `2052` into a **new EXE**.

Key points:

- **Never overwrites the original**; always emits a separate copy;
- **No global binary string replacement**; only resource text is processed;
- The original English (`1033`) resources are preserved and Simplified Chinese (`2052`) is added;
- Localization is not guaranteed to be 100% complete; some UI remains English.

> [!WARNING]
> Modifying PE resources invalidates YogaDNS's Authenticode signature. Windows SmartScreen or security software may warn about the unsigned copy. Only process installation files from trusted sources and always keep a backup of the original EXE. This project is not affiliated with or endorsed by YogaDNS.

## Features

| Capability | Notes |
| --- | --- |
| Resource extraction | Resource Hacker extracts `MENU` / `DIALOG` / `STRINGTABLE` (language `1033`) |
| Built-in translation | Ships `YogaDNS-zh-CN.json` |
| Translation import/export | Export templates, import and save JSON |
| Table editing | Edit translations inline; search by original, translation or context |
| Untranslated filter | Show only untranslated entries for new versions |
| Smart matching | Exact type + ID + control ID + original, falling back to same-type original |
| Placeholder validation | `%1`, `%s`, etc. must be preserved |
| Font adjustment | Dialog fonts become `Microsoft YaHei UI` 9 |
| Safe output | Output must not exist; input is never overwritten |
| Provenance | Records the source file SHA-256 |

## Requirements

| Scenario | Requirement |
| --- | --- |
| Use directly | Windows 10/11 x64; official `YogaDNS.exe`; `ResourceHacker.exe` |
| Self-contained build | No separate .NET runtime needed |
| Build from source | .NET 8 SDK; Windows 10/11; Resource Hacker |

## Installation

<details>
<summary>Use directly</summary>

1. Obtain `YogaDNS汉化工具.exe` (self-contained packages run as-is);
2. Ensure `tools\ResourceHacker\ResourceHacker.exe` exists (published packages include a `tools` subdirectory);
3. Double-click to start.

</details>

<details>
<summary>Build and publish</summary>

Place the `ResourceHacker.exe` obtained from Resource Hacker's official site at:

```text
tools\ResourceHacker\ResourceHacker.exe
```

Then:

```powershell
dotnet restore .\YogaDnsLocalizer.slnx
dotnet test .\YogaDnsLocalizer.slnx -c Release
dotnet build .\YogaDnsLocalizer.slnx -c Release

dotnet publish .\src\YogaDnsLocalizer.App\YogaDnsLocalizer.App.csproj `
  -c Release `
  -r win-x64 `
  --self-contained true `
  -p:PublishSingleFile=true `
  -o .\publish\YogaDNS汉化工具-win-x64
```

The MSBuild targets `CopyResourceHacker` / `CopyResourceHackerToPublish` copy `ResourceHacker.exe` into the output's `tools` subdirectory.

> [!WARNING]
> Resource Hacker's license restricts unlicensed public redistribution. You must provide the file yourself before building; whether you may ship it in your own package is your responsibility. The `tools/ResourceHacker/` directory in this repo is a local build input only.

</details>

## Quick Start

1. Start `YogaDNS汉化工具.exe`;
2. Click “Select EXE” and choose the official `YogaDNS.exe` (drag and drop also works);
3. Click “Built-in translation” to load the bundled Simplified Chinese;
4. Review/edit the “Translation” column; use search and “Untranslated only” as needed;
5. Click “Save” to export JSON (optional);
6. Click “Generate localized EXE” and enter a **new, non-existing** filename;
7. Run the generated copy; the original stays untouched.

## Usage

### Translation sources

| Button | Behavior |
| --- | --- |
| Built-in translation | Loads `Assets/YogaDNS-zh-CN.json` |
| Import translation | Loads an existing JSON file |
| Export template | Extracts a complete template from the current EXE (empty translations) |
| Save | Exports the current table as JSON |

### Matching rules

1. Exact `ResourceType + ResourceId + ControlId + Original` first;
2. Then reuse a translation by the same resource type and `Original`;
3. Unmatched new entries stay empty for manual completion;
4. `Status` records translation/matching state.

### Placeholders

Translations must preserve `%1`, `%s`, `%d`, etc. The tool validates them and warns when missing. Dropping placeholders can break runtime display.

### Dialog fonts

`FONT 8, "MS Shell Dlg"` / `"MS Shell Dlg 2"` in `DIALOG` resources is replaced with `FONT 9, "Microsoft YaHei UI"` to avoid tiny or garbled Chinese text.

## How It Works

```mermaid
graph TD
    A[Select YogaDNS.exe] --> B[Resource Hacker -extract 1033]
    B --> C[menus.rc / dialogs.rc / strings.rc]
    C --> D[RcResourceParser builds catalog]
    D --> E[TranslationCatalog matching and editing]
    E --> F[Write RC + change LANGUAGE to 2052]
    F --> G[Resource Hacker -action compile to .res]
    G --> H[Script -add ... ,2052]
    H --> I[SaveAs new EXE]
```

> Flow diagram (experimental); `ResourceHackerLocalizer.cs` is authoritative.

**Extraction**

```text
-extract menus.rc, MENU,,1033
-extract dialogs.rc, DIALOG,,1033
-extract strings.rc, STRINGTABLE,,1033
```

**Apply and write back**

1. Read the RC as UTF-16 LE and parse entries by type;
2. Replace originals with translations;
3. `LANGUAGE LANG_ENGLISH, SUBLANG_ENGLISH_US` → `LANGUAGE LANG_CHINESE, SUBLANG_CHINESE_SIMPLIFIED`;
4. Replace dialog fonts with `Microsoft YaHei UI`;
5. `-open <rc> -save <res> -action compile`;
6. Generate a script:

   ```text
   [FILENAMES]
   Exe=<original EXE>
   SaveAs=<output EXE>
   Log=<log>

   [COMMANDS]
   -add menus.zh-CN.res, MENU,,2052
   -add dialogs.zh-CN.res, DIALOG,,2052
   -add strings.zh-CN.res, STRINGTABLE,,2052
   ```

7. If the output file exists, the tool fails instead of overwriting.

## API Reference

This is a WPF GUI and provides **no CLI or public library**. Its external contracts are the **translation JSON file** and the **Resource Hacker script inputs**:

| Contract | Notes |
| --- | --- |
| Translation JSON | Top level carries format version, name, source-file info and `Items`; item fields are under Configuration |
| RC extraction | `-extract <file>, MENU\|DIALOG\|STRINGTABLE,,1033` |
| RC write-back | `-add <res>, MENU\|DIALOG\|STRINGTABLE,,2052` |
| Output rule | `SaveAs` must not exist; the input file is never overwritten |

The `ResourceType` / `ResourceId` / `ControlId` / `Original` / `Translation` / `Context` / `Status` fields are the only stable program-to-program interface.

## Placement and Restore

This tool is **not** a drop-in language-file patch. It generates a new EXE, therefore:

### Placement

1. During generation choose a filename different from the official EXE, e.g. `YogaDNS.zh-CN.exe`;
2. Prefer a separate directory or the same directory with a distinct name;
3. Leave the official `YogaDNS.exe`, installed DLLs, drivers and services untouched;
4. If YogaDNS is installed as a service/driver, the localized copy only affects the UI process you launch; the service itself is unaffected.

> [!WARNING]
> Never overwrite `C:\Program Files\YogaDNS\YogaDNS.exe` or the original file in an installer. Overwriting loses the vendor signature and the ability to roll back.

### Restore

- **Run the official `YogaDNS.exe`** to return to English;
- Delete or rename the localized copy to remove it;
- Remove any copies you placed elsewhere;
- No registry edits or backup restores are required;
- After a YogaDNS upgrade, regenerate the localized copy from the new EXE (existing translations can be reused by original text).

## Configuration

- No config file; translations live in JSON exported via “Save”;
- The JSON top level contains format version, translation name, source file info and items;
- Item fields:

| Field | Notes |
| --- | --- |
| `ResourceType` | `Menu` / `Dialog` / `String` |
| `ResourceId` | PE resource ID |
| `ControlId` | Dialog control or menu command ID; `0` when not applicable |
| `Original` | English source |
| `Translation` | Simplified Chinese; empty means untranslated |
| `Context` | Context information |
| `Status` | Translation/matching status |

- The working directory is created at runtime and holds `menus.rc`, `dialogs.rc`, `strings.rc`, `.res` files and logs;
- The source SHA-256 is recorded in the catalog to identify which version a translation was built from.

## Project Structure

```text
YogaDNS-Chinese/
├─ src/
│  ├─ YogaDnsLocalizer.App/       # WPF UI, bundled translations, publish config
│  └─ YogaDnsLocalizer.Core/      # Extraction, RC parsing, matching, write-back
├─ tests/
│  └─ YogaDnsLocalizer.Tests/     # xUnit tests
├─ tools/
│  └─ ResourceHacker/             # Local Resource Hacker drop directory
├─ work/                          # Intermediate resource files and scripts (development)
├─ YogaDNS.zh-CN_1.49.exe         # Example generated localized copy (working-tree file)
├─ YogaDnsLocalizer.slnx
└── README.md
```

## FAQ

**Q: The generated EXE is blocked by antivirus/SmartScreen.**
Resource modification invalidates the vendor signature; this is expected. Allow it manually after verifying provenance; do not disable system protection.

**Q: Some UI is still English after localization.**
Localization is not guaranteed complete. Fill missing entries via “Untranslated only” and regenerate.

**Q: Resource IDs changed in a new YogaDNS version.**
The tool falls back to “same type + English original”. Entries that still cannot match stay empty for manual work.

**Q: Output file already exists.**
The tool refuses to overwrite. Choose a new filename or delete the old copy.

**Q: Can I just replace a language file in the install directory?**
This tool does not produce a standalone language file, only a new EXE. If YogaDNS has no external `.mui`/language-pack mechanism, a separate copy is the only option.

**Q: Does it need Administrator?**
Generating a copy does not; writing into `Program Files` does, but writing there is not recommended.

## Contributing

1. New translations belong in JSON, not binaries;
2. RC parsing/matching changes need `tests/` coverage;
3. Before committing:

   ```powershell
   dotnet test .\YogaDnsLocalizer.slnx -c Release
   ```

4. Do not commit YogaDNS binaries, generated localized EXEs or Resource Hacker binaries unless your license review allows it.

## License

This repository **does not include a LICENSE file**. Resource Hacker is a third-party component under its own license; the YogaDNS name and trademarks belong to their respective owners.
