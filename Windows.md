# Windows

The following instructions describe how to install and compile BEMT on Windows using Python and Microsoft Visual C++.

## 1. Install system dependencies

Before installing BEMT, make sure the following tools are available:

- **Python 3.10 or later:** https://www.python.org/downloads/windows/
- **Git:** https://git-scm.com/downloads/win
- **Microsoft C++ Build Tools:** https://visualstudio.microsoft.com/visual-cpp-build-tools/

When installing Microsoft C++ Build Tools, select the **Desktop development with C++** workload.

Make sure the following components are included:
- MSVC C++ compiler (x64/x86)
- Windows SDK
- C++ CMake tools for Windows

After installation, restart your terminal.

## 2. Clone the repository

Open **PowerShell** and run:

```powershell
git clone https://github.com/jeromevandenberghe/BEMT.git
cd BEMT
```

## 3. Create a virtual environment

Create a Python virtual environment to isolate the project's dependencies:

```powershell
python -m venv bemt_env
```

Activate the environment:

```powershell
.\bemt_env\Scripts\Activate.ps1
```

Once activated, `(bemt_env)` should appear at the beginning of your terminal prompt.

If PowerShell prevents the activation script from running, execute:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then activate the environment again.

## 4. Install Python dependencies

Upgrade pip:

```powershell
python -m pip install --upgrade pip
```

Install the required Python libraries:

```powershell
python -m pip install -r requirements.txt
```

## 5. Install BEMT

Install BEMT in editable mode:

```powershell
python -m pip install -e .
```

This command compiles the C++ extension and installs the Python interface.

The compilation is handled automatically by CMake, scikit-build-core and pybind11.

Editable mode allows modifications to the Python source code without reinstalling the package. Changes to the C++ source code require rebuilding the extension.

## 6. Verify the installation

Run the following command:

```powershell
python -c "import bemt; print('BEMT installed successfully')"
```

If the installation is successful, the message should appear without an import error.

You can also run the X-57 propeller example:

```powershell
python tests/x57/test_x57_prop.py
```

## 7. Deactivate the environment

When finished, deactivate the virtual environment:

```powershell
deactivate
```

To reactivate it in a new PowerShell session, navigate to the BEMT directory and run:

```powershell
.\bemt_env\Scripts\Activate.ps1
```