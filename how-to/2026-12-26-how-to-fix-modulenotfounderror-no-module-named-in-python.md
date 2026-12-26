---
title: "How to Fix 'ModuleNotFoundError: No module named' in Python"
date: "2026-12-26T04:38:57.439Z"
slug: "how-to-fix-modulenotfounderror-no-module-named-in-python"
type: "how-to"
description: "Learn how to troubleshoot and fix the dreaded Python ModuleNotFoundError. Follow this practical, step-by-step guide to install packages, manage virtual environments, and resolve path issues."
keywords: "Python, ModuleNotFoundError, No module named, pip install, virtual environment, python path, fix python error"
---

## Problem Explanation

If you are working with Python, seeing the `ModuleNotFoundError` is an almost guaranteed rite of passage. Typically, your terminal or IDE outputs a traceback ending with something like `ModuleNotFoundError: No module named 'requests'` or `ModuleNotFoundError: No module named 'pandas'`. 

When this happens, your Python script has stopped executing abruptly. You will see this error message printed in your console or integrated development environment (IDE) output window whenever the Python interpreter attempts to import a module or package that it cannot locate within its current search path. Even if you are certain you wrote the code correctly, Python refuses to run the script until it finds the requested code library.

## Why It Happens

The root cause of a `ModuleNotFoundError` is straightforward: Python is looking for a package that has not been installed in the active environment, or it is looking in the wrong place. Python maintains a specific list of directories where it searches for modules (known as `sys.path`). If the module you are trying to import—whether it is a third-party library like NumPy or a custom local module you wrote yourself—does not reside in one of those directories, Python throws the error.

This commonly happens when you switch between different projects, forget to activate a virtual environment, use the wrong version of `pip`, or install a package globally while running your script inside an isolated environment. It can also occur if there is a simple typo in your import statement or if you saved a file with the same name as the standard library module you are trying to import.

## Step-by-Step Solution

### Step 1: Verify the Package is Installed
Before changing any configurations, verify whether the package is actually missing from your environment. Run the following command in your terminal to see a list of all installed packages:

```bash
pip list
```

If the package is absent from the resulting list, you need to install it. Use `pip` to download and install the required module:

```bash
pip install <package-name>
```
*(Replace `<package-name>` with the actual name of the module, such as `requests` or `matplotlib`.)*

### Step 2: Ensure You Are Using the Correct Python Environment
If you installed the module in Step 1, but the error persists, you likely have a mismatch between the Python interpreter executing your script and the environment where `pip` installed the package. To guarantee that you are installing the module to the exact Python executable running your code, use the module flag for `pip`:

```bash
python -m pip install <package-name>
```

If you use Python 3 specifically on a system that retains Python 2 legacy binaries, use:

```bash
python3 -m pip install <package-name>
```

### Step 3: Activate Your Virtual Environment
If you are working on a professional project, you should be using a virtual environment. If you forgot to activate it, your script will look at the global Python installation rather than your project-specific dependencies. 

Activate your virtual environment using the appropriate command for your operating system:

**On macOS and Linux:**
```bash
source venv/bin/activate
```

**On Windows (Command Prompt):
```cmd
venv\Scripts\activate.bat
```

**On Windows (PowerShell):
```powershell
.\venv\Scripts\Activate.ps1
```
Once activated, your terminal prompt will typically display the environment name in parentheses. Try running your script again.

### Step 4: Check for Typos in the Import Statement
Python is notoriously literal. A simple spelling mistake in your code will trigger a `ModuleNotFoundError` even if the package is installed correctly. 

Double-check your import statement against the official installation name of the package. For example, the popular image processing library is installed via `pip install Pillow`, but it is imported into your code as:

```python
import PIL
```
If you write `import pillow`, Python will fail to find it.

### Step 5: Fix Python Path Issues for Local Modules
If the missing module is not a third-party library from PyPI, but rather a custom script or folder you created yourself, the issue is likely your directory path. Python does not automatically look in every folder on your computer.

To fix this, ensure your script is in the same directory as the module you are trying to import, or add the directory to your system path at runtime:

```python
import sys
import os

# Add the parent directory to the Python path
sys.path.append(os.path.abspath(os.path.join(os.path.dirname(__file__), '..')))

import my_custom_module
```

### Step 6: Verify Your IDE Interpreter Settings
Many developers encounter this error because their IDE (such as VS Code or PyCharm) is configured to use a different Python interpreter than the terminal they are using to run `pip install`. 

In VS Code, open the Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`), type **Python: Select Interpreter**, and choose the specific virtual environment or Python installation where your packages are installed. In PyCharm, navigate to **Settings > Project > Python Interpreter** and ensure the correct environment is selected.

## Common Mistakes

A frequent mistake is running `pip install` globally while your terminal or IDE is pointing to an isolated virtual environment, or vice versa. Developers often run `pip install` and watch it succeed, only to run the script and receive the exact same error because the package went into the global system space instead of the project folder.

Another common pitfall is naming a local Python file after an existing module. For example, if you create a file named `random.py` or `math.py` in your project directory, Python will attempt to import your local file instead of the built-in library, or it will create circular import conflicts that manifest as module errors. Always give your custom scripts unique names.

## Prevention Tips

To avoid running into this error in the future, make it a strict habit to always create and activate a dedicated virtual environment (`python -m venv venv`) before starting any new Python project. This keeps your dependencies isolated and prevents global namespace pollution.

Additionally, always maintain a `requirements.txt` file for your projects. Whenever you install a new package, immediately run:

```bash
pip freeze > requirements.txt
```

When you move to a new machine or pull your code from a repository, you can instantly install all required dependencies with a single command: `pip install -r requirements.txt`. This ensures environment consistency across all your development workflows.