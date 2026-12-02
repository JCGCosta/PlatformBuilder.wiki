# 1. Getting Started

## Requirements

- Python 3.10+
- Node.js + npm (needed only for the generated web UI)

## Installation

### Installers (recommended)

Download the latest installer for your system from the [**Releases**](https://github.com/JCGCosta/PlatformBuilder/releases/latest) page. An internet connection is required during installation (Python 3.10+ and Node.js are downloaded/installed if missing, and the Python requirements are installed in a private virtual environment).

| System | File | How to install |
|--------|------|----------------|
| **Windows** (x64) | `PlatformBuilder-Setup.exe` | Run it and follow the wizard (no administrator rights needed). Windows SmartScreen may warn about an unsigned app: *More info → Run anyway*. Start it from the Start menu or the desktop shortcut. |
| **Linux** | `PlatformBuilder-linux.tar.gz` | `tar xzf PlatformBuilder-linux.tar.gz && cd PlatformBuilder && ./installer/install.sh`. Supports apt, dnf, pacman and zypper (may ask for `sudo` to install Python/Node.js). Start it from the application menu or with `platformbuilder` (needs `~/.local/bin` in `PATH`). |

To uninstall on Linux remove `~/.local/share/PlatformBuilder`, `~/.local/bin/platformbuilder` and `~/.local/share/applications/platformbuilder.desktop`; on Windows use *Apps & features*.

### From source

```bash
git clone https://github.com/JCGCosta/PlatformBuilder.git
cd PlatformBuilder

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Launching

Run it **from the `src` folder** (the tool reads its settings from `./settings/`):

```bash
cd src
python main.py
```

## The main window

The window has a header, a central area and a status bar.

| Area | Description |
|------|-------------|
| **Header** | Shows `PlatformBuilder - <project name>` and the **Switch to Admin Mode / Switch to User Mode** button. |
| **User panel** (default) | Toolbar, concept toolbox, canvas and the Output Console (terminal). |
| **Admin panel** | Project explorer and code editor, to write concepts. |
| **Status bar** | Short messages, e.g. `Admin Mode Active` or `Number of Matching Business Models: N`. |

![Main window](https://raw.githubusercontent.com/wiki/JCGCosta/PlatformBuilder/images/getting-started-window.png)

### Toolbar (User panel)

| Button | Purpose |
|--------|---------|
| **Project ▾** | New Project / Save Project / Load Project → [Projects](2-Projects) |
| **Settings** | Theme and font size → [Settings](3-Settings) |
| **Help** | Opens this wiki in the browser |
| **Load Concept Package** | Imports a package folder into the project → [Concepts and Packages](4-Concepts-and-Packages) |
| **UI Config** | Configures the generated web UI → [UI Configuration](7-UI-Configuration) |
| **RUN / STOP** | Generates and starts (or stops) the API and UI → [Running and Results](8-Running-and-Results) |

The panel at the bottom is the **Output Console** (the "terminal"): it logs every operation. Keep an eye on it while you follow the tutorial.
