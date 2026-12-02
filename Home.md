# Platform Builder – User Guide

**Platform Builder** is a desktop IDE that turns your own Python code into a web platform: you describe functions as *concepts*, wire them together on a canvas, and it generates a REST API and a web UI for the resulting pipelines.

> 📷 **IMAGE PLACEHOLDER** – `images/home-overview.png`: screenshot of the main window (User panel, with a few concepts connected).
>
> `![Platform Builder overview](images/home-overview.png)`

## Tutorial index

| # | Page | You will learn |
|---|------|----------------|
| 1 | [Getting Started](1-Getting-Started) | Install, launch, and the layout of the window |
| 2 | [Projects](2-Projects) | Create, save and load a project; what is inside the project folder (`.pbproj`, …) |
| 3 | [Settings](3-Settings) | Theme and font size of the tool |
| 4 | [Concepts and Packages](4-Concepts-and-Packages) | What a concept is, what a package is, how to organise the folders |
| 5 | [Admin Mode](5-Admin-Mode) | Create/edit concepts; where the `.ttl` is; programming the `.py` and reading incoming data |
| 6 | [Composing on the Canvas](6-Composing-on-the-Canvas) | Drag and drop, connecting concepts, UI objects, shortcuts |
| 7 | [UI Configuration](7-UI-Configuration) | Title, footer, sidebar and layout of the generated web UI |
| 8 | [Running and Results](8-Running-and-Results) | RUN/STOP, the terminal (Output Console), expected results |
| 9 | [Troubleshooting](9-Troubleshooting) | Common errors and how to read the logs |

## The 30-second workflow

```
Concept packages (.ttl + .py)  ──►  Canvas (drag, connect)  ──►  RUN  ──►  API + Web UI
        Admin mode                       User mode                 Output Console
```

1. Create (or load) a **project**.
2. **Load a concept package**, or create your own in **Admin mode**.
3. **Drag** concepts onto the canvas and **connect** outputs to inputs.
4. **Save**, then press **RUN**.
5. Open the generated web UI, fill in the inputs that were not connected, and run the pipeline.
