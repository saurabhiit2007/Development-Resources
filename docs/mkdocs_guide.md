# MkDocs: A Practical Guide

MkDocs is a fast, simple static site generator designed specifically for project documentation. You write your docs in Markdown, configure everything in a single `mkdocs.yml` file, and MkDocs turns it into a clean, navigable website. It pairs especially well with GitHub Pages for free, zero-infrastructure hosting.

---

## Quick Reference

```bash
# Install
pip install mkdocs mkdocs-material

# New project
mkdocs new .

# Preview locally
mkdocs serve

# Build static site
mkdocs build

# Deploy to GitHub Pages
mkdocs gh-deploy
```

---

## Step-by-Step Guide

### 1. Install MkDocs

Make sure you have Python 3.8+ installed, then:

```bash
pip install mkdocs
```

Verify the installation:

```bash
mkdocs --version
```

If you plan to use the Material theme (recommended — see Step 4), install it at the same time:

```bash
pip install mkdocs mkdocs-material
```

---

### 2. Initialize a Project

In your project directory, run:

```bash
mkdocs new .
```

This creates a minimal scaffold:

```
.
├── docs/
│   └── index.md
└── mkdocs.yml
```

- **`mkdocs.yml`** — the main configuration file. All site settings, navigation, themes, and plugins go here.
- **`docs/`** — the folder where all your Markdown files live. MkDocs will look here by default.

---

### 3. Configure mkdocs.yml

The `mkdocs.yml` file controls everything about your site. Here's a fuller example to start from:

```yaml
site_name: My Project Docs
site_description: Documentation for My Project
site_url: https://username.github.io/repo-name/
repo_url: https://github.com/username/repo-name
repo_name: username/repo-name

theme:
  name: material          # or 'readthedocs' / 'mkdocs' (default)

nav:
  - Home: index.md
  - Getting Started: getting-started.md
  - Usage: usage.md
  - About: about.md
```

**Key fields:**
- `site_name` — the title shown in the browser tab and header.
- `site_url` — the base URL of your deployed site (important for correct internal links).
- `repo_url` — adds a link to your GitHub repo in the header.
- `nav` — defines the sidebar navigation. If omitted, MkDocs will auto-generate it alphabetically from your `docs/` folder.

---

### 4. Add and Organize Your Content

Edit `docs/index.md` as your homepage, then add more pages:

```
docs/
├── index.md           # homepage
├── getting-started.md
├── usage.md
└── about.md
```

Each file is standard Markdown. You can also organize pages into subdirectories:

```
docs/
├── index.md
├── guide/
│   ├── installation.md
│   └── configuration.md
└── reference/
    └── api.md
```

And reference them in `nav` using their relative path:

```yaml
nav:
  - Home: index.md
  - Guide:
      - Installation: guide/installation.md
      - Configuration: guide/configuration.md
  - API Reference: reference/api.md
```

---

### 5. Add a Theme (Recommended)

The default theme is functional but basic. **Material for MkDocs** is the most widely used theme and offers a polished, responsive design with search, dark mode, and many extras.

Install it:

```bash
pip install mkdocs-material
```

Enable it in `mkdocs.yml`:

```yaml
theme:
  name: material
  palette:
    scheme: default       # or 'slate' for dark mode
  features:
    - navigation.tabs     # top-level nav as tabs
    - navigation.sections # show sections in sidebar
    - search.suggest      # autocomplete in search
```

Other built-in themes (no extra install needed): `readthedocs`, `mkdocs`.

---

### 6. Preview Locally

Start the local development server:

```bash
mkdocs serve
```

Open `http://127.0.0.1:8000` in your browser. The server watches for file changes and live-reloads automatically — no need to restart between edits.

To serve on a different port:

```bash
mkdocs serve --dev-addr=0.0.0.0:8080
```

---

### 7. Build the Static Site

To generate the static HTML files without deploying:

```bash
mkdocs build
```

This outputs everything to a `site/` folder. You can host this folder on any static file host (Netlify, S3, GitHub Pages, etc.).

> **Tip:** Add `site/` to your `.gitignore` — you don't need to commit the built output if you're using `gh-deploy`.
>
> ```
> site/
> ```

---

### 8. Deploy to GitHub Pages

Run:

```bash
mkdocs gh-deploy
```

This command builds the site, then pushes the `site/` folder to the `gh-pages` branch of your repository. GitHub Pages will serve it automatically.

After deploying, go to your repo on GitHub → **Settings → Pages** and confirm the source is set to the `gh-pages` branch. GitHub will show you your live URL, typically `https://username.github.io/repo-name/`.

To rebuild and redeploy after any changes, just run the same command again:

```bash
mkdocs gh-deploy
```

---

### 9. Automate Deployment with GitHub Actions (Optional)

Instead of running `gh-deploy` manually, you can automate it on every push to `main`. Create `.github/workflows/docs.yml`:

```yaml
name: Deploy Docs

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.x'
      - run: pip install mkdocs mkdocs-material
      - run: mkdocs gh-deploy --force
```

Every push to `main` will now rebuild and redeploy your docs automatically.

---

## Tips and Gotchas

**Keep `site/` out of version control.** The `site/` folder is generated output — commit `mkdocs.yml` and your `docs/` folder, not the build artifacts.

**`nav` is optional but recommended.** Without a `nav` block, MkDocs auto-generates navigation alphabetically. This is fine for small projects but quickly becomes messy. Define `nav` explicitly once you have more than a few pages.

**`site_url` matters for deployment.** If you're deploying to a subpath (like GitHub Pages at `/repo-name/`), set `site_url` correctly so internal links and assets resolve properly.

**Markdown extensions.** MkDocs supports standard Markdown, but you can enable extras in `mkdocs.yml`:

```yaml
markdown_extensions:
  - admonition          # note/warning/tip callout boxes
  - tables              # GFM-style tables
  - toc:
      permalink: true   # adds anchor links to headings
  - pymdownx.highlight  # syntax-highlighted code blocks (requires Material)
```

**Plugins.** MkDocs has a plugin ecosystem. A useful one for larger projects:

```yaml
plugins:
  - search             # built-in, enabled by default
  - minify:            # pip install mkdocs-minify-plugin
      minify_html: true
```
