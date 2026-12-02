# 4. Concepts and Packages

## What is a concept?

A **concept** is *any function* you describe with an ontology. It is the building block of the platform. It is made of **two files with the same name**:

| File | Role |
|------|------|
| `<Name>.ttl` | The **description** (an OntologyToAPI business model). Declares the **inputs** (`bm:hasParameter`), the **outputs** (`bm:hasOutputMetadata`) and where the code is (`excode:hasPythonFile`, `excode:hasFunction`). |
| `<Name>.py` | The **implementation**: an entry-point function, e.g. `async def Run<Name>(data)`. |

Platform Builder knows nothing about your domain: a simulator, an optimiser, a data connector, an ETL step or an ML model are all just concepts. Any **output** can feed any **input** of another concept as long as the **types match**.

A `.ttl` is recognised as a concept when it contains an individual that has `bm:hasExternalCode`.

> 📷 **IMAGE PLACEHOLDER** – `images/concept-node.png`: a concept node on the canvas, with its inputs (left) and outputs (right) coloured by type.
>
> `![Concept node](images/concept-node.png)`

## What is a package?

A **package** is a **folder of concepts**. Inside a package, **sub-folders group** the concepts. The toolbox shows them as a tree:

```
package  ▸  folder  ▸  concept
```

### Folder organisation

```
MyPackage/                      ← the package (what you select in "Load Concept Package")
├── Simulators/                 ← a folder (group) of concepts
│   ├── LoadSimulator.ttl
│   └── LoadSimulator.py
├── Optimization/
│   ├── Optimizer.ttl
│   └── Optimizer.py
└── Connectors/
    ├── ApiConnector.ttl
    └── ApiConnector.py
```

Rules of thumb:

- Every concept = one `.ttl` + one `.py` with the **same base name**, in the same folder.
- Concepts live **inside a folder of the package** (`package/folder/Concept`). The tool loads **every `.ttl` found under the package folder**, so organise it the way that makes sense to you.
- The `excode:hasPythonFile` path in the `.ttl` is relative to the folder that **contains** the package, e.g. `"./MyPackage/Optimization/Optimizer.py"`. When you create concepts with the Admin mode this path is filled for you and kept consistent on rename/move.
- Names use letters, digits and `_`, starting with a letter.

## Loading a package into a project

1. Open (or create) a project.
2. Click **Load Concept Package** and select the package folder.
3. The package is **copied** into `<project>/concept_packages/` and registered in the `.pbproj`.
4. The tree in the toolbox is refreshed. The Output Console reports e.g. `Loaded 5 concept(s); the package was copied to: …`

If nothing is found you get *"No concepts found – no ontology under the selected folder declares a business model"*.

> 📷 **IMAGE PLACEHOLDER** – `images/package-load.png`: the toolbox tree (package ▸ folder ▸ concept) after loading a package.
>
> `![Loaded package](images/package-load.png)`

Loading a package that is already in the project **refreshes its copy**.

## Removing a package or folder

Right-click a package or folder in the toolbox → **Remove** (or the **Remove Selected Package** button). It asks for confirmation. ⚠️ The files are **deleted from disk** and this cannot be undone. Concepts of that package are also removed from the canvas.

## Reloading after editing

After editing concept files in the Admin mode, the User panel reloads them (keeping what is on the canvas). The console shows `Concept files were reloaded.`
