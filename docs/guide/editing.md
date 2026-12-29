# How to Edit This Site

Every page on this website is just a plain-text **Markdown (`.md`) file** inside the `docs/` folder of your `UBTL/UBTL.github.io` repository.

## How GitHub Pages Works Here

1. You write or edit `.md` files in `docs/`.
2. You save (commit) those changes to the `main` branch.
3. GitHub runs the workflow in `.github/workflows/deploy.yml`.
4. That workflow turns your Markdown files into HTML/CSS using **Zensical** and publishes them to `https://ubtl.github.io/`.

---

## Option 1: Edit Directly in Your Browser (Easiest)

You don't need any tools installed to update your wiki:

1. Click the **pencil icon** at the top-right of any page on this site (or open the `docs/` folder on [GitHub](https://github.com/UBTL/UBTL.github.io/tree/main/docs)).
2. Make your edits in the browser.
3. Click **Commit changes...** → commit directly to `main`.
4. Wait ~1 minute and refresh `https://ubtl.github.io/`.

To create a brand-new page on GitHub:

1. Open the `docs/` folder (or a subfolder like `docs/notes/`).
2. Click **Add file → Create new file**.
3. Name it something like `my-new-page.md` and commit.
4. Add it to the `nav` list in `zensical.toml` so it shows up in the sidebar.

---

## Option 2: Edit Locally on Your PC

Your local copy lives in `WOLF-DECOMP/UBTL.github.io`.

1. Edit or add `.md` files inside `docs/`.
2. Update `zensical.toml` if you added new pages or sections.
3. Push your changes:

```powershell
git add .
git commit -m "Update docs"
git push
```

### Optional: Preview Changes Before Pushing

If you have Python installed, you can preview the site live on your own machine:

```powershell
pip install -r requirements.txt
zensical serve
```

Open `http://127.0.0.1:8000` in your browser—it refreshes automatically as you save files.

---

## Adding Pages & Sections to the Menu

Open `zensical.toml` and edit the `nav` list under `[project]`:

```toml
nav = [
    { "Home" = "index.md" },
    { "Guide" = [
        { "How to Edit This Site" = "guide/editing.md" },
        { "Markdown Cheat Sheet" = "guide/markdown.md" },
    ] },
    { "Notes" = [
        { "Example Note" = "notes/example.md" },
        { "My Second Page" = "notes/second-page.md" },
    ] },
]
```

Each entry maps `"Display Title" = "path/relative/to/docs.md"`.

## Adding Images

1. Put your image in `docs/assets/my-image.png`.
2. Reference it in Markdown:

```markdown
![Description of image](../assets/my-image.png)
```
