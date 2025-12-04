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