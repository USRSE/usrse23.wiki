# Notebooks Submissions / Repository Checklist

:warning: This content is a work in progress and is subject to change :warning:

## Access/Permissions

- [ ] The repository is public

## Contents

The repository should contain the following files:

- [ ] `README.md` which should contain
  - Title
  - Abstract
  - Any necessary instructions for use
  - For data dashboards/web apps: a walk-through of typical usage, intended for reviewers to reproduce
- [ ] **Notebook file** in any of the following formats
  - `.qmd` (reproducible documents)
  - `.ipynb` (interactive notebook)
  - `.Rmd` (interactive notebook)
- [ ] **Environment files** in any of the following formats
  - [`environment.yml`](https://mybinder.readthedocs.io/en/latest/examples/sample_repos.html#conda-environment-with-environment-yml) (Python/Conda and R/Conda)[RECOMMENDED]
  - [`requirements.txt`](https://mybinder.readthedocs.io/en/latest/examples/sample_repos.html#python-environment-with-a-requirements-txt) (Python/pip)
  - [`install.R` and optionally `runtime.txt`](https://mybinder.readthedocs.io/en/latest/examples/sample_repos.html#specifying-an-r-environment-with-a-runtime-txt-file) (R/MRAN)
  - [`DESCRIPTION` and optionally `runtime.txt`](https://mybinder.readthedocs.io/en/latest/examples/sample_repos.html#specifying-an-r-environment-by-having-a-description-file) (R/MRAN)
- [ ] **Optional: Additional packaging file** to set up your own local library
  - `pyproject.toml` / [`setup.py`](https://mybinder.readthedocs.io/en/latest/examples/sample_repos.html#python-package-with-setup-py) (Python)