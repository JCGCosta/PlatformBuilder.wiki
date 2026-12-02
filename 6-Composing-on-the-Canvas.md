# 6. Composing on the Canvas

The canvas (User panel) is where concepts become **pipelines**.

## Drag and drop a concept

1. In the **Concepts** tree on the left, expand `package ▸ folder`.
2. **Drag** a concept and **drop** it on the canvas.
3. A node appears with its **inputs on the left** and **outputs on the right**. Hover a port to see `name : type`.

You can drop the **same concept several times**; each copy gets its own instance number (`Name`, `Name#2`, `Name#3`, …). All instances share the same `.ttl`/`.py`, so they are **one endpoint** in the API – only the node repeats.

> 📷 **IMAGE PLACEHOLDER** – `images/canvas-drag-drop.png`: dragging a concept from the toolbox onto the canvas.
>
> `![Drag and drop](images/canvas-drag-drop.png)`

## Connect concepts

1. Press on an **output port** (right side) of a node and **drag** to an **input port** (left side) of another node.
2. While you drag, the compatible inputs are highlighted. Release on one to create the link.

A link is accepted only when:

- it goes from an **output** to an **input**,
- the two ports belong to **different** concepts,
- the **types match** (ports share the same colour when they have the same type),
- it does **not create a cycle**.

Incompatible links are simply refused.

> 📷 **IMAGE PLACEHOLDER** – `images/canvas-connect.png`: a connection being dragged, with compatible ports highlighted.
>
> `![Connecting](images/canvas-connect.png)`

### Port colours

| Type | Colour |
|------|--------|
| `str` | blue |
| `int` | green |
| `float` | teal |
| `bool` | purple |
| `list` | orange |
| `dict` | red |
| `UploadFile` | grey |
| other | automatic |

## UI objects: choose how a result is displayed

Under the concepts there is a **"Show an output as"** box with four built-in **UI objects**. They are purple nodes available in every project. Connect any output to the **Data** input of one to choose how the value is shown in the generated web UI. They are not served by the API.

| Object | Accepts | Shown as |
|--------|---------|----------|
| **Graph** | `dict` or `list` | A chart (`line`, `bar`, `scatter`, `pie`). A dict with `independent` and `dependent` series, or a list of records (first column is the X axis). Hover the port to see the exact schema. |
| **Table** | `list` | A table; one record (dict) per row. |
| **Text** | any | Plain text (strings as-is, other values as JSON). |
| **Image** | base64 `str` | An image (PNG, JPEG, GIF, WebP, BMP, SVG). |

**Right-click** a UI object → **Rename…** to set its title: that is the title of the visualisation in the generated platform.

## Pipelines (business models)

Concepts that are wired together form a **pipeline** (a *business model*). They are executed in **dependency order**. The status bar shows `Number of Matching Business Models: N`.

- Inputs that **no connection feeds** are **exposed to the platform user** (asked in the web UI). If the same input name exists in several concepts, it is prefixed with the concept name.
- Inputs that **are connected** are filled automatically with the output of the previous concept.

## Canvas controls

| Action | How |
|--------|-----|
| Pan | Middle-mouse drag, or the scroll bars |
| Zoom | `Ctrl` + mouse wheel, `Ctrl` + `+` / `-`, `Ctrl` + `0` to reset |
| Select | Click a node or a connection |
| Delete selection | `Delete` or `Backspace` (deleting a node removes its connections) |
| Copy / Paste | `Ctrl+C` / `Ctrl+V` (copies the nodes and the connections between them) |
| Undo / Redo | `Ctrl+Z` / `Ctrl+Y` (or `Ctrl+Shift+Z`) |

## Expected result of a good composition

- Every connection is drawn as a line between ports of the same colour.
- The status bar counts your pipelines.
- Don't forget to **Project ▾ → Save Project**.

> 📷 **IMAGE PLACEHOLDER** – `images/canvas-full-pipeline.png`: a complete pipeline (e.g. data source → processing → Graph and Table).
>
> `![Full pipeline](images/canvas-full-pipeline.png)`
