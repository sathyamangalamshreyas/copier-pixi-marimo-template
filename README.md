# Copier template: Pixi + marimo

A small Copier template for general-purpose Python projects managed with Pixi. It includes marimo notebooks, Python scripts, Ruff, ty, and prek.

## Requirements

- Git
- Copier 9.3.1 or newer
- Pixi 0.84.0 or newer
- VS Code (optional)

## Initialize the template repository

After unzipping this directory, initialize it as a Git repository and commit the template before using it. This gives Copier a revision to record and makes future template updates practical.

```bash
cd /path/to/copier-pixi-marimo-template
git init
git add .
git commit -m "Initial Pixi and marimo Copier template"
```

## Generate a project

```bash
copier copy /path/to/copier-pixi-marimo-template ./my-project
cd my-project
git init
pixi install
pixi run hooks-install
git add .
git commit -m "Initial project scaffold"
```

Copier asks for a project name, a Pixi workspace slug, and a Python version. The default Python version is 3.12. Initialize Git in the generated project before installing hooks. The generated `.copier-answers.yml` records the template revision and answers for future `copier update` operations; do not edit that file manually.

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

## Tool sources

- Python and Ruff: conda-forge
- marimo, ty, and prek: PyPI

The template targets Apple Silicon macOS (`osx-arm64`) and Linux x86-64 (`linux-64`). It intentionally does not include Intel macOS (`osx-64`) or Windows in its initial platform matrix.

## Lockfile

The generated project starts without a `pixi.lock`. Run `pixi install` after generation to resolve the selected Python version and create the lockfile. Commit `pixi.lock`; do not commit `.pixi/`.
