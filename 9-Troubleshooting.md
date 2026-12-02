# 9. Troubleshooting

Always start by reading the **Output Console** (bottom of the User panel).

| Problem | Cause / fix |
|---------|-------------|
| *"The folder must be empty to create a new project."* | Pick or create an empty folder. |
| *"No active project"* | Create or load a project first. |
| *"The project file is corrupted or missing some critical information"* | The `.pbproj` is invalid JSON or lacks required fields; restore it from a backup or recreate the project. |
| *"No concepts found"* when loading a package | No `.ttl` under the folder has an individual with `bm:hasExternalCode`. Check the `.ttl`. |
| *"The concept package folder cannot contain the project folder."* | Do not select a folder that contains your project. |
| A connection is refused | The types differ, the ports belong to the same concept, or the link would create a cycle. Hover the ports to compare `name : type`. |
| A concept fails when running | Check that `excode:hasFunction` equals the function name in the `.py`, that the parameter labels in the `.ttl` equal the keys used in `data.params`, and that the returned keys match the declared outputs. |
| The API does not start | `pip install ontologytoapi`; check the port is free. |
| The UI does not start | Install Node.js/npm; read `src/generated/ui/ui.log`. |
| UI changes are not visible | Press **STOP** and **RUN** again – UI Config is applied on generation. |
| Edits in Admin mode are not on the canvas | Switch back to the User mode so the files reload. |

## Where things are

| What | Path |
|------|------|
| Generated API runner | `src/generated/runAPI.py` |
| Generated web UI | `src/generated/ui/` |
| Pipeline views (`.ttl`) | `src/generated/ui/public/ontologies/views/` |
| UI log | `src/generated/ui/ui.log` |
| Session (last project) | `src/settings/session.json` |
