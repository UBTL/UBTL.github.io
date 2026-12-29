# UBTL Docs

Live site: **https://ubtl.github.io/**

This repository hosts a static wiki/documentation site built with [Zensical](https://github.com/zensical/zensical) and published automatically via GitHub Pages.

## How It Works

1. Edit or add Markdown (`.md`) files inside the `docs/` folder.
2. Add any new pages to the `nav` list in `zensical.toml` (or let Zensical auto-discover them).
3. Commit and push to `main` (or edit directly on GitHub in your browser).
4. GitHub Actions automatically rebuilds and updates `https://ubtl.github.io/` in about a minute.

## Optional Local Preview

```bash
pip install -r requirements.txt
zensical serve
```

Then open `http://127.0.0.1:8000` in your browser.
