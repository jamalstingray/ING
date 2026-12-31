# Contributing to ING

For a change to the planner, start with `src/ing/`, `spec/` and `tests/`.
The installers and editor integrations have their own build steps.

## Set up a checkout

Run these commands from the repository root with Python 3.10 or newer.
CI tests Python 3.10 through 3.13 on Windows, macOS and Linux.

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS and Linux**

```sh
python3 -m venv .venv
. .venv/bin/activate
```

**On all three platforms**, install the checkout in editable mode and run the tests.
The optional `jsonschema` package enables validation of real outputs against the published schemas.

```sh
python -m pip install -e . jsonschema
python -m unittest discover -s tests -v
ing --version
```

To check the portable build as CI does, use a fresh output name each time.
The builder refuses to overwrite an existing archive.

```sh
python scripts/build_zipapp.py ing.pyz
python ing.pyz --version
python scripts/portable_smoke.py ing.pyz
```

## Find the code

| File in `src/ing/` | Purpose |
| --- | --- |
| `__init__.py` | Exposes the package version and public Python API. |
| `__main__.py` | Starts the CLI for `python -m ing`. |
| `cli.py` | Parses commands and writes their output. |
| `model.py` | Validates documents and orders tasks by dependency. |
| `engine.py` | Reads local evidence, evaluates checks and computes or verifies snapshots and plans. |
| `report.py` | Renders escaped, standalone HTML reports. |
| `health.py` | Checks the local Python runtime and available features. |
| `desktop.py` | Opens the optional Tk interface. |
| `workspace_ui.py` | Provides the data operations behind the guided desktop workflow. |
| `schemas/manifest.schema.json` | Describes the input graph and the checks a task can request. |
| `schemas/snapshot.schema.json` | Describes captured evidence and check results. |
| `schemas/plan.schema.json` | Describes the planner's decisions and evidence. |

## Add an artifact check

Follow `text_contains` through the code for a small example.

1. Define the inputs and expected result in [the format guide](spec/ING-1.md).
   Add a passing example, a failing example and a malformed rule to `tests/test_ing.py`.
2. Validate the rule's fields and limits in `model.check`. Evaluate the supplied
   bytes in `engine.evaluate`. Keep checks data-only so a manifest cannot run commands.
3. Add the rule shape to `spec/manifest.schema.json` and the new check kind to
   `spec/snapshot.schema.json` and `spec/plan.schema.json`. Copy the three files
   byte for byte to `src/ing/schemas/`. In PowerShell use
   `Copy-Item spec/*.schema.json src/ing/schemas/`. On macOS or Linux use
   `cp spec/*.schema.json src/ing/schemas/`.
4. Run the suite again. `tests/test_schemas.py` compares the packaged copies with
   `spec/` and validates a manifest, snapshot and plan. Exercise the new rule in
   those outputs too.

## Generated files and editor copies

Edit the schemas in `spec/` first. Do not hand-edit their packaged copies,
the zipapp, or generated snapshots, plans and reports. Rebuild them from source.
The JetBrains plugin ships a separate manifest schema in
`packaging/jetbrains/src/main/resources/schemas/`. The VS Code extension uses
[draft-07 projections](integrations/vscode/SCHEMA-PROVENANCE.md) with different
definition and reference syntax. Check both integrations when the format changes
and preserve their schema dialects and release provenance.
