# 5. Admin Mode

The **Admin mode** is where concepts are written. Toggle it with the **Switch to Admin Mode** button in the header (and **Switch to User Mode** to go back). It needs an open project.

> If there are unsaved files in the editor when you leave, you will be asked what to do with them.

> 📷 **IMAGE PLACEHOLDER** – `images/admin-overview.png`: the Admin panel – Project Explorer on the left, editor with tabs on the right.
>
> `![Admin mode](images/admin-overview.png)`

## The panels

- **Project Explorer** – tree of the packages, folders and concept files of the project (the `.pbproj` is hidden).
- **Code editor** – syntax highlighting, line numbers, tabs, unsaved-changes handling and Python syntax checking. Double-click a file to open it.

## Creating packages, folders and concepts

Use the **`+`** button above the explorer:

| Action | What it does |
|--------|--------------|
| **New Package…** | Creates an empty package folder in the project and registers it. |
| **New Folder…** | Creates a folder (group) inside a chosen package. |
| **New Concept…** | Choose package, folder and name; creates `<Name>.py` and `<Name>.ttl` from a ready-to-edit template. |

Right-click an item for **Rename…**, **Move…** and **Remove**. Rename/move keep everything consistent automatically: the `excode:hasPythonFile` paths in the `.ttl`, the packages registered in the project and the concepts already placed on the canvas.

## Where the concept is actually built: the `.ttl`

Open `<Name>.ttl`. The important parts of the generated template are:

```turtle
# Endpoint Parameters (Expected Inputs)
MyConcept:ExampleInput rdf:type owl:NamedIndividual , bm:Parameter ;
                       bm:hasParameterLabel "ExampleInput" ;
                       bm:hasParameterType  "float" .

# Expected Outputs (types are used to match them with inputs of other concepts)
MyConcept:status rdf:type owl:NamedIndividual , md:Metadata ;  md:hasType "str" .
MyConcept:desc   rdf:type owl:NamedIndividual , md:Metadata ;  md:hasType "str" .
MyConcept:result rdf:type owl:NamedIndividual , md:Metadata ;  md:hasType "float" .

# The Business Model (the concept shown in the platform)
MyConcept:MyConcept rdf:type owl:NamedIndividual , MyConcept:MyConcept_Class ;
    bm:hasExternalCode   MyConcept:MyConceptFunction ;
    bm:hasParameter      MyConcept:ExampleInput ;
    bm:hasOutputMetadata MyConcept:status , MyConcept:desc , MyConcept:result .

# External Code (the Python entry point)
MyConcept:MyConceptFunction rdf:type owl:NamedIndividual , excode:ExternalCode ;
    excode:hasFunction   "RunMyConcept" ;
    excode:hasPythonFile "./MyPackage/MyFolder/MyConcept.py" ;
    excode:requiresLib   "pydantic" .
```

| Triple | Meaning |
|--------|---------|
| `bm:hasParameter` | An **input** of the concept. |
| `bm:hasParameterLabel` | The input **name** – the key you read in Python (`data.params["…"]`) and the label shown in the UI. |
| `bm:hasParameterType` | The input **type** (`str`, `int`, `float`, `bool`, `list`, `dict`, `UploadFile`, …). Ports are colour-coded by type. |
| `bm:hasOutputMetadata` | An **output**; `md:hasType` is its type. Used to decide which inputs it can connect to. |
| `excode:hasFunction` | Name of the Python entry-point function. **Must match** the function name in the `.py`. |
| `excode:hasPythonFile` | Path of the `.py` file. |
| `excode:requiresLib` | Python libraries the code needs. |

> 💡 **To add an input:** declare a new `bm:Parameter` individual and add it to `bm:hasParameter`. **To add an output:** declare a new `md:Metadata` individual and add it to `bm:hasOutputMetadata`. After saving, go back to the User mode (the files are reloaded).

## Programming the `.py`: how data comes in and goes out

The entry-point function receives a `data` object. The inputs declared in the `.ttl` arrive in **`data.params`**, keyed by their `bm:hasParameterLabel`:

```python
from OntologyToAPI import handle_upload_file  # helper to read files uploaded through the API/UI

async def RunMyConcept(data):
    # 1. Read the inputs
    value = data.params.get("ExampleInput")
    if value is None:
        return {"status": "ERROR", "desc": "ExampleInput is required."}

    # 2. Your business logic
    result = _process(value)

    # 3. Return the outputs: keys must match bm:hasOutputMetadata in the .ttl
    return {"status": "OK", "desc": "Executed successfully.", "result": result}

def _process(x: float) -> float:
    return x * 2
```

### Rules

1. The function name must equal `excode:hasFunction` (`Run<Name>` by convention) and be `async`.
2. **Validate inputs** and return `{"status": "ERROR", "desc": "<message>"}` when something is wrong – the message is shown to the user.
3. On success return `status: "OK"`, a `desc`, and **one key per declared output**. These values are what gets passed to the inputs of the next concepts.
4. **Output types should match** what the `.ttl` declares – that is what the canvas uses to allow a connection.

### Receiving files (`UploadFile` inputs)

Declare the parameter as `bm:hasParameterType "UploadFile"`; the UI then shows a file picker. In Python:

```python
file_path = handle_upload_file(data.params["MyCSV"])   # returns the path of the saved file
if ".csv" not in file_path:
    return {"status": "ERROR", "desc": "The file must be a .csv."}
df = pd.read_csv(file_path)
```

### Receiving data from another concept

There is **nothing special to do**. If an output of concept A is connected to an input of concept B on the canvas, B simply finds that value in `data.params` under the name of the input – exactly as if the user had typed it.

> 📷 **IMAGE PLACEHOLDER** – `images/admin-ttl-and-py.png`: a `.ttl` and its `.py` open side by side in the editor tabs.
>
> `![ttl and py](images/admin-ttl-and-py.png)`

## Saving and syntax checks

Save files with the editor's save action; unsaved tabs are flagged. Python syntax errors are reported by the editor. After editing, switch back to the **User mode** – the console prints `Concept files were reloaded.`
