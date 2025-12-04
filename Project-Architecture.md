# Project Architecture

This project was intentionally structured to follow modern Python packaging standards, making it robust, maintainable, and easy to distribute.

## The `src`-Layout

The repository uses a `src`-layout. This is a best practice where all the actual package code lives inside a `src` directory.

**Key advantages of this layout:**
-   **Prevents Accidental Imports**: It forces you to install the package (even in editable mode with `pip install -e .`) to test it. You can't accidentally import the local files, which ensures that what you're testing is the same as what a user will get.
-   **Clean Root Directory**: The project's root directory is kept clean, containing only configuration, documentation, and test files, not the package source code itself.
-   **Unambiguous for Build Tools**: Tools like `setuptools` know exactly where to find the package source code, which prevents many common packaging errors.

## File and Directory Breakdown

Here is a description of the key files and directories in the project:

-   **`pyproject.toml`**: The heart of the project's configuration. This single file tells Python's build tools everything they need to know: the project name, version, dependencies, author, and how to find the package's source code. It replaces older files like `setup.py` and `setup.cfg`.

-   **`src/loan_risk_predictor/`**: This is the main Python package directory. Everything inside here is what gets installed when a user runs `pip install loan_risk_predictor`.
    -   `__init__.py`: An empty file that tells Python that this directory should be treated as a package.
    -   `data/training.csv`: The dataset is included directly inside the package, ensuring that the code can always find its data.
    -   `data_preprocessing.py`: Contains all logic for loading, cleaning, encoding categorical features, and scaling the numerical data.
    -   `model.py`: Contains the logic for splitting the data, training the `DecisionTreeClassifier`, and evaluating its performance.
    -   `train.py`: Acts as the main entry point for the command-line execution. It orchestrates the calls to the data preprocessing and model training functions to run the full pipeline.

-   **`.github/workflows/`**: This directory contains the Continuous Integration / Continuous Deployment (CI/CD) configuration for GitHub Actions.
    -   `publish-to-pypi.yml`: This workflow file defines a job that automatically runs whenever a new "release" is created on GitHub. It builds the package and uploads it to PyPI, automating the entire release process.

-   **`notebooks/`**: This directory holds the original Jupyter/Kaggle notebook where the initial data exploration and model prototyping was performed. It is not included in the final installable package but is kept for historical and documentation purposes.

-   **`LICENSE`**: The MIT License file, which defines the permissions and terms of use for the software.

-   **`README.md`**: The main landing page for the GitHub repository, providing a high-level overview.