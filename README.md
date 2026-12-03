# ELVIS technical report template

This repository contains a LaTeX template for the Learn Lab ELVIS final
sensor-demonstrator technical report. It uses the `report` document class,
stores chapters in `chapters/`, and imports them from `report.tex`. The
bibliography remains in `report.tex`.

## Import into Overleaf

### From a GitHub Release ZIP (recommended for a quick start)

1. Open the [latest GitHub Release](https://github.com/pletzer-itu/ELVIS-technical-report/releases/latest)
   and download its **Source code (zip)**.
2. In Overleaf, select **New Project → Upload Project** and upload the ZIP.
3. In **Menu → Main document**, select `report.tex` (it may be inside the
   extracted project folder).
4. In **Menu → Compiler**, select **pdfLaTeX**, then recompile.

The ZIP must preserve the `chapters/` and `images/` folders alongside
`report.tex`. The bibliography is included in `report.tex`; generated files
such as `.aux` and `.log` are not needed.

### From the public GitHub repository

To create an Overleaf project directly from the public repository, select
**New Project → GitHub repo**, choose this repository, and select **Import to
Overleaf**. Connect your GitHub account if prompted. Then set `report.tex` as
the main document and choose **pdfLaTeX** as the compiler.

This creates a new Overleaf project from the repository. See Overleaf's
[GitHub synchronization documentation](https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/github-synchronization)
for details.

## Build locally with VS Code

1. Install a LaTeX distribution providing `pdflatex` and the `geometry`,
   `fontenc`, `graphicx`, `hyperref`, `booktabs`, and `tabularx` packages.
2. Install the **LaTeX Workshop** extension in VS Code.
3. Get the project files by either:
   - Cloning the repository:
     ```sh
     git clone https://github.com/pletzer-itu/ELVIS-technical-report.git
     ```
   - Or downloading **Source code (zip)** from the
     [latest GitHub Release](https://github.com/pletzer-itu/ELVIS-technical-report/releases/latest),
     then extracting it.
4. Open the project folder in VS Code, then open `report.tex` and build it
   with LaTeX Workshop.

The [`.vscode/settings.json`](.vscode/settings.json) file provides an example
LaTeX Workshop configuration that runs `pdflatex` twice to update
cross-references and the table of contents.
