# 2. Projects

A **project** is a folder on your disk. Everything the tool needs for your platform lives inside it, so you can copy or move the folder and open it elsewhere.

## Create a project

1. Create an **empty folder** where you want the project to live (the folder name becomes the project name).
2. Click **Project ▾ → New Project** and select that folder.
3. The header changes to `PlatformBuilder - <name>` and the Output Console confirms it.

> ⚠️ The folder **must be empty**. If it is not, the tool refuses with *"The folder must be empty to create a new project."*

> 📷 **IMAGE PLACEHOLDER** – `images/project-new.png`: the *New Project* folder picker and the header after creation.
>
> `![New project](images/project-new.png)`

## What is inside the project folder

```
MyProject/
├── MyProject.pbproj      # project file (JSON)
├── concept_packages/     # copies of the packages imported or created in this project
│   └── MyPackage/
│       └── MyFolder/
│           ├── MyConcept.ttl
│           └── MyConcept.py
└── ui_config.json        # settings of the generated web UI (created when you configure it or press RUN)
```

| File / folder | Content |
|---------------|---------|
| `<Project>.pbproj` | JSON with the project metadata: `project_info` (name, path), `concepts_sources` (the registered packages, relative to the project folder), `active_concepts` (concepts placed on the canvas with their x/y position and instance number) and `connections` (output → input links). It is managed by the tool; you normally never edit it by hand. |
| `concept_packages/` | When you **Load Concept Package**, the package is **copied** here and the project's copy is the one used. Editing the original folder afterwards does not change the project. |
| `ui_config.json` | Title, footer, sidebar width etc. of the generated UI. Missing keys fall back to defaults. |

Platform Builder also remembers, per machine, the last opened project and the canvas scroll position (`src/settings/session.json`), so it reopens where you left off.

## Save a project

**Project ▾ → Save Project** writes the current canvas (which concepts are placed, where, and how they are connected) into the `.pbproj` file.

> 💡 Save before pressing **RUN** – the generated platform is built from the canvas.

## Load a project

**Project ▾ → Load Project**, then pick the `.pbproj` file. The tool validates it, reloads every registered package, redraws the canvas and restores the scroll position. If the file is corrupted or missing required fields you get an error dialog describing the problem.

> 📷 **IMAGE PLACEHOLDER** – `images/project-load.png`: the *Load Project* dialog showing the `.pbproj` filter.
>
> `![Load project](images/project-load.png)`

## Project actions require an active project

*Load Concept Package*, *UI Config* and the Admin mode all need an open project; otherwise you get a **"No active project"** message.
