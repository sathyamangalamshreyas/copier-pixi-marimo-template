# Copier template: Pixi + marimo

A small Copier template for general-purpose Python projects managed with Pixi. It includes marimo notebooks, Python scripts, Ruff, ty, and prek.

## Requirements

- Git 2.28 or newer (for `git init --initial-branch`)
- Copier 9.19.2 or newer
- Pixi 0.84.0 or newer
- VS Code (optional)

## Generate a project

The template's `_tasks` initializes a Git repository on `main` automatically. Because this template runs a Git task, Copier must trust the repository. Add the exact source you use to your Copier `settings.yml`, or pass `--trust` after reviewing the template.

Use the SSH repository URL to generate a project, Copier selects the latest stable Git tag by default:

<pre><code>copier copy \
  git@github.com:sathyamangalamshreyas/copier-pixi-marimo-template.git \
  ./my-project</code></pre>

To pin a particular release instead, specify --vcs-ref, for example:

<pre><code>copier copy \
  <b>--vcs-ref v0.2.1</b> \
  git@github.com:sathyamangalamshreyas/copier-pixi-marimo-template.git \
  ./my-project</code></pre>

After generation:

```bash
cd my-project
pixi install
pixi run hooks-install
git add .
git commit -m "Initial project scaffold"
```

Copier asks for a project name, a Pixi workspace slug, a Python version, and a GitHub user/organisation. Global Copier defaults can prefill `user_name`, `user_email`, and `github_user`.

## Generated project commands

```bash
pixi run lint          # Fix/lint/format scripts and notebooks
pixi run lint-py       # Lint and format scripts/
pixi run lint-nb       # Lint, validate, and format notebooks/
pixi run typecheck     # Type-check scripts/ and notebooks/
pixi run type-py       # Type-check scripts/
pixi run type-nb       # Type-check notebooks/
pixi run hooks         # Run all prek hooks
```

Create and edit notebooks with the marimo VS Code extension or run:

```bash
pixi run marimo edit notebooks
```

## Tool sources and platforms

- Python and Ruff: conda-forge
- marimo, ty, and prek: PyPI
- Apple Silicon macOS: `osx-arm64`
- Linux x86-64: `linux-64`

Intel macOS (`osx-64`) and Windows are intentionally not included in the initial platform matrix.

## Lockfile

The generated project starts without a `pixi.lock`. Run `pixi install` after generation to resolve dependencies and create it. Commit `pixi.lock`; do not commit `.pixi/`.

## Updating generated projects

The generated `.copier-answers.yml` records the template source, revision, and answers. Use `copier update` to bring template-managed files forward. The generated README, scripts, tests, notebooks, and data directories are project-owned: they are copied on initial generation but excluded from future template updates. The Pixi manifest, Ruff/ty/VS Code settings, and other template-managed files remain eligible for updates.
