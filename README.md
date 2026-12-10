# Welcome

This repository contains everything you need for your Posit Academy course (FEMA Disaster Declarations): your **project milestones** (in `milestones/`) and the **starter files for the IDE tutorials** (in `tutorials/`). You will work in Positron using a dedicated instance of Posit Workbench (instructions for accessing Posit Workbench will be shared at the beginning of your course). You clone this repository **once**; the **Set Up Posit Workbench** tutorial on your course site walks you through it.

**By accessing these Posit Academy course materials, you agree to Posit's [End User License Agreement](https://posit.co/about/eula/) and [Learning Services Agreement](https://posit.co/learning-services-agreement/).**

## What is in this repository

- **`milestones/`**: the weekly project milestone files (`.qmd`), with the `data/`, `assets/` and `images/` they use

- **`tutorials/`**: one folder per IDE tutorial, each with its starter `.qmd` file and any data or images it needs

## Getting started

If Positron shows a **Restricted Mode** banner when you open this folder, click **Trust this folder** in the Console, then click **Trust**.

**Step 1: Install the Python packages** (one environment covers the milestones and the tutorials)

1. Open the **Terminal** tab (just to the right of the **Console** tab). The Terminal starts at the top level of this folder; stay there.

2. Copy and paste this command into the Terminal and press <kbd>Enter</kbd>:

   ```bash
   uv venv --allow-existing && uv pip install jupyter pandas palmerpenguins plotnine scikit-learn statsmodels
   ```

   This uses [uv](https://docs.astral.sh/uv/), a fast Python package manager, to create one virtual environment (a `.venv` folder at the top level of this repository) and install the packages into it. The milestones and every tutorial folder share this one environment, so you run this command only once.

   Wait until it finishes, about 5 minutes: the `$` prompt returns and the Terminal tab's name changes from **uv** back to **bash**. You don't need to run the `source .venv/bin/activate` line that uv prints.

**Step 2: Tell Positron to use this environment.**

1. Open the **`milestones/`** folder: click **Open** (top left) > **Open Folder...**, click this repository's folder, then `milestones`, then **OK** (**OK** again if the list only changes). The window reloads and closes your open files. (Positron runs code from the folder you open, and the milestones read their data as `data/...`.)

2. Click the interpreter button in the top right corner of Positron. It shows **Start Session**, or the name of a Python or R version. (If a menu of running sessions opens, click **New Console Session...** first.)

3. Select the Python whose path is `~/academy-python-fema/.venv/bin/python` (usually labelled **(uv: academy-python-fema)**), even if another one is marked **Suggested**: the **(Global)** Pythons don't have your packages.

Positron remembers this choice for `milestones/`. Each `tutorials/<folder>/` lists the same Python; select it there once too. For step-by-step instructions with screenshots, see the **Set Up Posit Workbench** tutorial on your course site.

**Step 3: Open your first milestone.**

1. In the Explorer, open `fema_01_python-intro.qmd`

2. Follow the instructions in this file to complete the exercises

## Working directory: where to run code from

The milestone files read their data as `data/<file>.csv` and the tutorial files read theirs the same way, each relative to **its own folder**. Rendering a document with the **Preview** button works from any folder once that folder's Python is selected, because Quarto runs it inside the document's own folder. Running code *interactively* depends on the IDE:

- **Positron** runs Console code from the folder you opened. Open **`milestones/`** (**Open > Open Folder...**, Step 2) before running milestone chunks interactively; if you open the top level of this repository instead, `pd.read_csv('data/...')` cannot find the file. The install line (Step 1) is run once, at the top level.

- **Tutorials**: when a tutorial asks you to open its starter file, open that tutorial's folder (**Open > Open Folder...** > `tutorials/<folder>`) and select the same Python once; the Explorer shows one folder at a time, and the **Open** menu lists your recent folders.

## Milestones (`milestones/`)

| Week | File | Title |
|---|---|---|
| Week 1 | `milestones/fema_01_python-intro.qmd` | Python Basics |
| Week 2 | `milestones/fema_02_python-wrangle.qmd` | Wrangle rows and columns |
| Week 3 | `milestones/fema_03_python-functions.qmd` | Write functions |
| Week 4 | `milestones/fema_04_python-summarize.qmd` | Summarize data |
| Week 5 | `milestones/fema_05_python-types.qmd` | Data types |
| Week 6, Track 1 | `milestones/fema_06_python-track_01_report.qmd` | Track I: Report and publish |
| Week 6, Track 2 | `milestones/fema_06_python-track_02_visualize.qmd` | Track II: Data visualization |
| Week 6, Track 3 | `milestones/fema_06_python-track_03_model.qmd` | Track III: Transform and model |

### One milestone at a time

You have access to all of the milestone files for your project, but we encourage you to **only focus on the milestone corresponding to the current week of your Academy course**. Milestone files are numbered sequentially according to the week of the course.

## IDE tutorials (`tutorials/`)

These tutorials run in your browser but ask you to work with files in your IDE alongside the tutorial. When a tutorial asks you to open a starter file, open the corresponding folder inside `tutorials/`:

| Folder | Starter file | Tutorial |
|--------|--------------|----------|
| `tutorials/01-quarto-survey/` | `penguins.qmd` | Report with Quarto: author a data analysis document |
| `tutorials/02-quarto-layouts/` | `sleep.qmd` | Quarto layouts: tabsets, columns, and margins |
| `tutorials/03-quarto-parameterize/` | `tx-housing.qmd` (+ `data/`) | Parameterize a Quarto report |
| `tutorials/04-quarto-slideshow/` | `storms.qmd` (+ `data/`) | Build a Quarto revealjs slideshow |

