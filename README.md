# Speech AI from Scratch

Follow five seconds of speech from sampled pressure variations to a transcript. Explore aliasing with a live graph, check your recall and reproduce the feature shapes in a Python notebook.

[Read the chapters on GitHub](docs/index.md) · [Feature extraction notebook](notebooks/features.ipynb) · [GitHub Pages](https://tarun-infiniteloop.github.io/speech-ai-from-scratch/)

## Read or edit

Open `docs/speech-fundamentals.html` directly for the original offline edition. The searchable website uses the Markdown chapters in `docs/`. Preview it from this folder with Python 3.12.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m mkdocs serve
```

Open http://127.0.0.1:8000/. For the optional notebook install JupyterLab, NumPy and librosa in the same environment.

## Add a lesson

Edit a chapter or add a numbered Markdown file and register it in `mkdocs.yml`. Start with the previous concept, show a worked example and a common mistake, then add a recall question and sources. Keep recordings and personal data out of Git. The standalone offline edition is a snapshot and needs separate updates.

Run `python -m mkdocs build --strict` before committing. GitHub Actions checks pull requests and main. On main, the workflow publishes the built site to GitHub Pages. For initial setup, choose GitHub Actions in Settings → Pages → Source, then run Build speech notes on main.
