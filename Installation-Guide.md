# Installation Guide

This guide covers how to install the `loan-risk-predictor` package. There are two primary methods: installing from PyPI for general use, and installing from source for development.

## Prerequisites

-   **Python 3.7+**
-   **pip** (Python's package installer)

It is strongly recommended to use a virtual environment to avoid conflicts with other projects or your system's Python installation.

### Setting Up a Virtual Environment (Recommended)

1.  **Create a new directory** for your project and navigate into it.
2.  **Create the virtual environment**:
    ```bash
    python -m venv venv
    ```
3.  **Activate the environment**:
    *   **On macOS and Linux**:
        ```bash
        source venv/bin/activate
        ```
    *   **On Windows**:
        ```bash
        .\venv\Scripts\activate
        ```
    Your terminal prompt should now be prefixed with `(venv)`.

## Option 1: Install from PyPI (For Users)

This is the simplest and recommended method for most users.

With your virtual environment activated, run the following command:

```bash
pip install loan-risk-predictor
```

This will download and install the latest stable version of the package from the Python Package Index (PyPI).

## Option 2: Install from Source (For Developers)
If you plan to contribute to the project or want to work with the very latest (unreleased) code, you should install it from a local clone of the repository.

Clone the GitHub repository:
```bash
git clone https://github.com/shanujans/loan-risk-prediction.git
```
Navigate into the project directory:
```bash
cd loan-risk-prediction
```
Install in "editable" mode:
Set up a virtual environment as described above. Then, run:

```bash
pip install -e .
```

The -e or --editable flag creates a link to your source code, so any changes you make to the files will be immediately reflected when you run the package.

## Verifying the Installation
To ensure the package was installed correctly, run the main training script:

```bash
python -m loan_risk_predictor.train
```
If the installation was successful, you will see output detailing the data loading, preprocessing, and model training process, followed by an accuracy report.

