
### 1. Install system dependencies

Open a terminal and run:

```bash
sudo apt update
sudo apt install git build-essential python3-dev python3-venv
```

### 2. Clone the repository

```bash
git clone https://github.com/jeromevandenberghe/BEMT.git
cd BEMT
```

### 3. Create a virtual environment

```bash
python3 -m venv bemt_env
source bemt_env/bin/activate
```

### 4. Install Python dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 5. Install BEMT

```bash
python -m pip install -e .
```

This command compiles the C++ extension and installs the Python interface in editable mode.

### 6. Verify the installation

```bash
python -c "import bemt; print('BEMT installed successfully')"
```

You can also run the X-57 propeller example:

```bash
python tests/x57/test_x57_prop.py
```