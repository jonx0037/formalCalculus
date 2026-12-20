# formalCalculus notebooks

Each published formalCalculus topic has a companion notebook in `notebooks/<folder>/`. The topic's `notebookPath` frontmatter names the exact file, and the videos point here.

## Running a notebook

Clone the repository, then work inside the topic's folder. The commands below use [uv](https://docs.astral.sh/uv/); plain `pip` works too.

```bash
cd notebooks/<folder>
uv run --with-requirements requirements.txt --with jupyterlab jupyter lab
```

Every notebook needs only `numpy`, `scipy` and `matplotlib`, and each folder's `requirements.txt` lists the ones it imports. The notebooks are tested with Python 3.12: each one runs headless, top to bottom, against its own `requirements.txt`.

To re-execute a notebook without opening it:

```bash
uv run --python 3.12 --with-requirements requirements.txt --with nbconvert --with ipykernel \
  jupyter nbconvert --to notebook --execute --output executed.ipynb <notebook>.ipynb
```

## What lives here

Each topic folder holds the notebook and its `requirements.txt`. Notebooks that save figures write them to their own folder, or to a `figures/` folder inside it. The figures and HTML exports are not committed: GitHub renders the `.ipynb`, which carries the same outputs. Backups, run logs, caches and virtual environments are excluded by `.gitignore`.
