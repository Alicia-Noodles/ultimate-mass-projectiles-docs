# Ultimate Mass Projectiles documentation

Edit the pages in `content/` and run the following from this directory using Python 3.12.

    python -m pip install -r requirements.txt
    zensical serve

For a release, run `zensical build --clean --strict`, keep the empty `docs/.nojekyll` file, and commit both the Markdown and the generated `docs/`. GitHub Pages serves the `/docs` directory on the main branch.
