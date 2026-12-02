# 1. Getting Started

## Requirements

- Python 3.10+
- Node.js + npm (needed only for the generated web UI)

## Installation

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

> 📷 **IMAGE PLACEHOLDER** – `images/getting-started-window.png`: the window with the areas labelled (header, toolbar, toolbox, canvas, Output Console, status bar).
>
> `![Main window](images/getting-started-window.png)`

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
