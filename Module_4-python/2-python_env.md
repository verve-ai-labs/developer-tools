## CREATING AND MANAGING PYTHON ENVIRONMENTS

### 1 What is a Python Environment?

A Python environment is an isolated workspace that contains a Python interpreter and the packages required for a particular project.

Python environments help developers manage dependencies and prevent conflicts between different projects.

**Key Concepts:**
- **Global Environment:** The default Python installation and its globally installed packages.
- **Virtual Environment:** An isolated Python environment created for a specific project.
- **Interpreter:** The Python executable used to run a program.
- **Dependencies:** External packages and libraries required by a project.
- **Environment Isolation:** Keeping project packages separate from other projects.

### 2 Why Use Virtual Environments?

Virtual environments are useful because they:

- Prevent dependency conflicts between projects.
- Allow different projects to use different package versions.
- Keep project dependencies organised.
- Make projects easier to share and reproduce.
- Avoid unnecessarily installing packages globally.

### 3 Creating a Virtual Environment

Python provides the built-in `venv` module to create virtual environments.

First, create a project directory:

```bash
mkdir python_project
cd python_project
```

Create a virtual environment:

```bash
python -m venv venv
```

This creates a directory named `venv` containing an isolated Python environment.

**Key Concepts:**
- **python:** Runs the Python interpreter.
- **-m:** Executes a Python module as a script.
- **venv:** Built-in module used to create virtual environments.
- **venv:** The directory name used for the environment in this example.

### 4 Activating a Virtual Environment

After creating the environment, activate it before installing project dependencies.

**Windows Command Prompt:**

```bash
venv\Scripts\activate
```

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

**macOS and Linux:**

```bash
source venv/bin/activate
```

When activated, the environment name usually appears at the beginning of the terminal prompt.

Example:

```bash
(venv) C:\python_project>
```

### 5 Installing Packages in a Virtual Environment

Once the environment is activated, use `pip` to install external Python packages.

Example:

```bash
python -m pip install requests
```

Check installed packages:

```bash
python -m pip list
```

Check the installed package version:

```bash
python -m pip show requests
```

**Key Concepts:**
- **pip install:** Installs an external Python package.
- **pip list:** Displays installed packages.
- **pip show:** Displays information about an installed package.

### 6 Deactivating a Virtual Environment

To leave the active virtual environment, execute:

```bash
deactivate
```

This returns the terminal to its previous Python environment.

### 7 Managing Dependencies with requirements.txt

A `requirements.txt` file records the external packages required by a Python project.

Generate the file:

```bash
python -m pip freeze > requirements.txt
```

Example contents:

```text
requests==2.32.3
```

Install dependencies from the file:

```bash
python -m pip install -r requirements.txt
```

**Key Concepts:**
- **pip freeze:** Lists installed packages and their versions.
- **requirements.txt:** A file containing project dependencies.
- **Version Pinning:** Specifying package versions to improve consistency across development environments.

### 8 Selecting a Python Interpreter in VS Code

Visual Studio Code allows developers to select the Python interpreter associated with a project.

Learn how to:

- Open a Python project in VS Code.
- Open the Command Palette using `Ctrl + Shift + P`.
- Search for `Python: Select Interpreter`.
- Select the interpreter inside the project's virtual environment.
- Open a new integrated terminal.
- Run Python files using the selected interpreter.

The selected interpreter helps VS Code identify the correct packages and environment for the project.

### 9 Recommended Python Project Structure

A simple Python project can be organised as follows:

```text
python_project/
│
├── venv/
│
├── main.py
│
├── requirements.txt
│
└── README.md
```

- **venv/:** Contains the virtual environment.
- **main.py:** Main application file.
- **requirements.txt:** Stores project dependencies.
- **README.md:** Provides project information and instructions.

**Best Practices:**
- Create a separate virtual environment for each project.
- Do not commit the `venv` directory to Git.
- Add `venv/` to `.gitignore`.
- Keep dependencies documented in `requirements.txt`.
- Activate the correct environment before installing packages or running programs.
  
