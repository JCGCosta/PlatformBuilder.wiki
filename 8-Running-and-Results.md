# 8. Running and Results

## RUN

1. Make sure the canvas is what you want and **save** the project.
2. Click the green **RUN** button.
3. In the **Run** dialog choose where to serve:

| Field | Default |
|-------|---------|
| API IP | `127.0.0.1` |
| API port | `5000` |
| UI IP | `127.0.0.1` |
| UI port | `3000` |

4. Confirm. The button turns red and reads **STOP**.

![Run dialog](https://raw.githubusercontent.com/wiki/JCGCosta/PlatformBuilder/images/run-dialog.png)

### What gets generated

1. **API** – the `.ttl`/`.py` of the concepts used are copied to `src/generated/`, a `runAPI.py` is written (OntologyToAPI + FastAPI/uvicorn, CORS enabled) and started. **One endpoint per concept.** Swagger docs: `http://<api_host>:<api_port>/docs`.
2. **Web UI** – a Vite/React app is generated in `src/generated/ui/`, hosting OntologyToUI. **One view (`.ttl`) per pipeline** is written in `src/generated/ui/public/ontologies/views/`, with its steps in execution order, the inputs left to the user and the outputs chosen to be shown. Open `http://<ui_host>:<ui_port>`.

## The terminal: Output Console

The dark panel at the bottom of the User panel is the **Output Console**. It is the place to confirm that each operation succeeded. Typical messages:

| Operation | Message you should see |
|-----------|------------------------|
| Open Settings | `Settings updated.` |
| Load a concept package | `Loaded N concept(s); the package was copied to: <path>` |
| Remove package/folder | `Removed the package '<name>'.` |
| Back from Admin mode | `Concept files were reloaded.` |
| Save UI Config | `UI settings saved to <path>. …` |
| Press RUN | `Generating the API and UI for N business model(s)...` |
| API ready | `API runner written to …` then `API started at http://<host>:<port>/docs` |
| UI ready | `UI generated at … with N view(s): …` then `UI starting at http://<host>:<port> (progress in …/ui.log)` |
| End of start-up | `Engine operations completed.` |
| Press STOP | `API and UI stopped.` |

Warnings you may see:

| Message | Meaning |
|---------|---------|
| `There are no concepts in the canvas.` | Drop at least one concept before RUN. |
| `The 'ontologytoapi' package is not installed …` | `pip install ontologytoapi`. |
| `npm was not found; install Node.js …` | Install Node.js; the API still works. |
| `Could not load concepts from <source>: …` | A registered package is missing or has invalid files. |

The UI's own progress is also written to `src/generated/ui/ui.log`.

![Output console](https://raw.githubusercontent.com/wiki/JCGCosta/PlatformBuilder/images/run-console.png)

## Using the generated platform

1. Open the UI URL. The sidebar lists your pipelines/business models (named by your [UI Config](7-UI-Configuration)).
2. Select one. You are asked **only for the inputs that were not connected** on the canvas.
3. Fill them (upload files where an input is `UploadFile`) and run.
4. The UI calls each concept's endpoint **in dependency order**, passing outputs into the next inputs.
5. The results appear using the **UI objects** you attached (Graph, Table, Text, Image).

### Expected results

- **Success:** every step returns `status: "OK"` and the Graph/Table/Text/Image blocks show their data.
- **Failure:** the step that returned `{"status": "ERROR", "desc": "…"}` shows its `desc` – this is the message you wrote in the `.py`.

![UI inputs](https://raw.githubusercontent.com/wiki/JCGCosta/PlatformBuilder/images/run-ui-inputs.png)
>
After you press **Run**, the step bar at the top of the view shows each concept with a ✔ and the **time it took** (e.g. `0.430 s`). Below the **Run** button, the **Visualizations** section shows each UI object you attached; every one has a **Raw** tab with the underlying data.

![Pipeline executed: inputs, step timings and Run button](https://raw.githubusercontent.com/wiki/JCGCosta/PlatformBuilder/images/run-ui-results1.png)

**Graph** – line, bar, scatter or pie charts built from a `dict` or a list of records:

![Graph results](https://raw.githubusercontent.com/wiki/JCGCosta/PlatformBuilder/images/run-ui-results2.png)

**Table** – a list of records, one row per item:

![Table results](https://raw.githubusercontent.com/wiki/JCGCosta/PlatformBuilder/images/run-ui-results3.png)

**Text** and **Image** – a text summary and a base64 image (here a heat map):

![Text and image results](https://raw.githubusercontent.com/wiki/JCGCosta/PlatformBuilder/images/run-ui-results4.png)

Another image output (a network topology):

![Image result](https://raw.githubusercontent.com/wiki/JCGCosta/PlatformBuilder/images/run-ui-results5.png)

At the end, the **Results** section lists every concept with its execution time; expand one to see its raw output.

## STOP

Press **STOP** (the same button) to stop both the API and the UI. Press **RUN** again after changing the canvas or the concept files.
