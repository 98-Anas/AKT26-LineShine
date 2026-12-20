# Scripts

Helper scripts. You don't need them to study or run the homework; they rebuild generated files. Run them from the repository root.

| Script | What it does | Run it with |
|---|---|---|
| [build_notebook.py](build_notebook.py) | Rebuilds the Week 1 notebook: keeps the course's Part A from [`week1-data-preprocessing/original/`](../week1-data-preprocessing/original/) and adds our Part B | `uv run python scripts/build_notebook.py` |
| [answers.py](answers.py) | The written answers that `build_notebook.py` puts into the Week 1 notebook | (imported, not run on its own) |
| [build_tracker.py](build_tracker.py) | Builds the Excel workbooks and Notion tables in [`tracker/`](../tracker/) | `uv run --with openpyxl python scripts/build_tracker.py` |
