# Beyond-Contact SaveEditor

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0284c7?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-b45309?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-65a30d?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0369a1?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-7c3aed?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

*Version 1.2.0*

---

## Overview

**Beyond-Contact SaveEditor** is a cross‑platform, open‑source utility designed to read, modify, and rewrite save files for the popular simulation game *Beyond‑Contact*. The tool provides a clean graphical user interface (GUI) as well as a powerful command‑line interface (CLI) for developers, modders, and enthusiasts who wish to customize their gameplay experience without altering the core game files.

The editor respects the original file format specifications, performs comprehensive validation on every change, and writes the resulting data back to disk in a way that is fully compatible with the official game client. Whether you want to adjust character attributes, unlock new content, or simply back up and restore your progress, Beyond‑Contact SaveEditor offers a safe, transparent, and repeatable workflow.

All code is released under the permissive **MIT License**, encouraging community contributions, extensions, and integration with other tools in the *Beyond‑Contact* ecosystem.

---

## Key Features

- **Full Save‑File Compatibility**
 - Reads and writes the exact binary layout used by the official game (v1.0‑v2.5).
 - Automatic detection of file version and endianness.

- **Graphical User Interface (GUI)**
 - Modern, responsive UI built with **Electron** and **React**.
 - Real‑time preview of changes with colour‑coded validation warnings.

- **Command‑Line Interface (CLI)**
 - Scriptable batch processing for power users.
 - JSON‑based import/export for easy version control of save modifications.

- **Data Validation & Integrity Checks**
 - Checksums are recalculated automatically after each edit.
 - Built‑in sanity checks prevent illegal values (e.g., negative experience points).

- **Backup & Restore**
 - One‑click creation of timestamped backups before any modification.
 - Restore any previous backup directly from the UI or CLI.

- **Extensible Plugin System**
 - Plugins can be written in JavaScript/TypeScript to add new editors for future game expansions.

- **Multi‑Platform Support**
 - Tested on Windows (10/11), macOS (Catalina and later), and major Linux distributions (Ubuntu, Fedora, Arch).

- **Internationalisation (i18n)**
 - English UI bundled; community translations can be added via simple JSON language packs.

---

## Configuration

Beyond‑Contact SaveEditor can be customised through a single configuration file named `config.json`. The file lives in the user’s configuration directory:

| OS | Path |
|----|------|
| Windows | `%APPDATA%\BeyondContact\SaveEditor\config.json` |
| macOS | `~/Library/Application Support/BeyondContact/SaveEditor/config.json` |
| Linux | `~/.config/BeyondContact/SaveEditor/config.json` |

A minimal example configuration is shown below:

```json
{
 "autoBackup": true,
 "backupFolder": "backups",
 "maxBackups": 10,
 "theme": "dark",
 "language": "en",
 "cli": {
    "defaultExportFormat": "json",
    "logLevel": "info"
 }
}
```

### Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `autoBackup` | Boolean | `true` | When enabled, the editor creates a backup before any write operation. |
| `backupFolder` | String | `"backups"` | Relative path (from the editor’s working directory) where backup files are stored. |
| `maxBackups` | Integer | `5` | Maximum number of backup files to retain; older files are purged automatically. |
| `theme` | `"light"` \| `"dark"` | `"light"` | UI colour scheme. |
| `language` | String (ISO‑639‑1) | `"en"` | Language code for UI localisation. |
| `cli.defaultExportFormat` | `"json"` \| `"yaml"` | `"json"` | Preferred format when exporting data via CLI. |
| `cli.logLevel` | `"error"` \| `"warn"` \| `"info"` \| `"debug"` | `"info"` | Verbosity of CLI logs. |

After editing `config.json`, restart the application (or re‑run the CLI) for changes to take effect.

---

## Usage

### Graphical User Interface

1. **Launch the Application**
 - On Windows: double‑click `BeyondContactSaveEditor.exe`.
 - On macOS: open `BeyondContact SaveEditor.app`.
 - On Linux: run `beyond-contact-saveeditor` from a terminal or launch the desktop shortcut.

2. **Open a Save File**
 - Click **File → Open** or drag‑and‑drop the `.bcsave` file onto the main window.
 - The editor will display a summary pane showing player name, current level, and total playtime.

3. **Navigate the Data Tree**
 - The left panel presents a hierarchical view (Characters → Stats, Inventory, Achievements, etc.).
 - Selecting a node reveals editable fields on the right.

4. **Edit Values**
 - Click a field to edit; numeric fields enforce min/max ranges automatically.
 - For list‑type fields (e.g., inventory items), use the **Add**, **Remove**, and **Duplicate** buttons.

5. **Validate Changes**
 - The status bar shows a green checkmark when all fields pass validation.
 - Hover over the warning icon to see detailed messages.

6. **Save & Backup**
 - Press **Ctrl + S** (or click the floppy‑disk icon).
 - If `autoBackup` is enabled, a timestamped backup will be stored in the configured `backupFolder`.

7. **Export / Import JSON**
 - **File → Export → JSON** writes a human‑readable representation of the save data.
 - **File → Import → JSON** loads a previously exported file, merging changes after validation.

8. **Plugin Management**
 - Open **Settings → Plugins** to enable or disable installed plugins.
 - New plugins can be dropped into the `plugins` directory (found under the same folder as `config.json`).

### Command‑Line Interface

The CLI is ideal for automation, CI pipelines, or bulk processing. All commands share a common syntax:

```bash
bcsaveeditor <command> [options] <path-to-save>
```

#### Common Commands

| Command | Description |
|---------|-------------|
| `info` | Prints a concise summary of the save file (player name, level, etc.). |
| `list` | Shows a tree view of all sections and keys. |
| `edit <key> <value>` | Modifies a single field identified by a dot‑separated key (e.g., `character.0.stats.health 150`). |
| `backup` | Creates a manual backup without modifying the file. |
| `restore <timestamp>` | Restores a backup created at the given timestamp. |
| `export --format=json|yaml` | Writes the entire save data to a file (`<save>.json` or `<save>.yaml`). |
| `import <file>` | Reads a JSON/YAML file and merges it into the save after validation. |
| `plugin install <url>` | Downloads and installs a plugin from a public repository. |
| `plugin list` | Lists all installed plugins and their status. |

#### Example Workflow

```bash
# 1. Show basic info
bcsaveeditor info MySave.bcsave

# 2. Create a backup (optional, if autoBackup is disabled)
bcsaveeditor backup MySave.bcsave

# 3. Increase player level to 42
bcsaveeditor edit player.level 42 MySave.bcsave

# 4. Export the modified save to JSON for version control
bcsaveeditor export --format=json MySave.bcsave

# 5. Validate that the checksum is correct (implicit in any write operation)
bcsaveeditor info MySave.bcsave
```

All CLI commands return exit codes compatible with standard shell scripting: `0` on success, non‑zero on failure. Detailed error messages are printed to `stderr`.

---
