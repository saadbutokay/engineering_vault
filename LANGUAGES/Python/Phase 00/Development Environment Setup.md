Before a carpenter builds furniture, they set up their workshop.  
Before you write Python, you set up your environment.

**A *development environment* is:**
```
Your computer
    │
    ├── Python (the language interpreter)
    ├── VS Code (where you write code)
    ├── Terminal (how you control everything)
    ├── Virtual Environments (isolated workspaces per project)
    └── pip / Poetry (how you install tools)
```
**Get this right once. It'll serve you for years.**

Use [[Terminal Cheatsheet|this]] : Terminal Cheatsheet;
Watch [this](https://youtu.be/G9_FNnApn_E) : Python Virtual Environments;
Watch [this](https://youtu.be/Y21OR1OPC9A) : Python VE (`venv` and `pip`);
Watch [this](https://youtu.be/Ji2XDxmXSOM) : Python `Poetry`;
Watch [this](https://youtu.be/8zggSBvTQbM) : Python `uv`;
Watch [this](https://youtu.be/BDkr0HH_QAQ) : Python `Poetry` vs `uv`;

---
## 1. Installing Python

### 1.1 What is Python the interpreter?
```
You write:          Python reads it:         Computer does it:
─────────────────────────────────────────────────────────────
print("Hello")  →  "oh, print means         → displays
                    show text on screen"       "Hello"
```
Python is the program that READS and RUNS your code. Without it, your `.py` files are just text files.

### 1.2 Installing Python

#### Step 1: Check if Python is already installed
Open your terminal and type:
```bash
python3 --version
```

You'll see one of these:
```bash
# Good — already installed:
Python 3.12.3

# Not installed:
command not found: python3
```

#### Step 2: Install Python 3.12+

**Windows:**
1. Go to [python.org/downloads](https://python.org/downloads)
2. Download Python 3.12.x (the latest 3.12)
3. Run the installer
4. ⚠️ **CRITICAL:** Check **"Add Python to PATH"** checkbox.
5. Click "Install Now"
6. Verify: Open Command Prompt → type: `python --version`

**Mac:**
```bash
# Option 1: Using Homebrew (recommended)
# First install Homebrew if you don't have it:
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Then install Python:
brew install python@3.12

# Verify:
python3 --version
```

**Linux (Ubuntu/Debian):**
```bash
# Update package list first
sudo apt update

# Install Python
sudo apt install python3.12 python3.12-venv python3-pip

# Verify
python3 --version
```

### 1.3 `python` vs `python3`
```
On most systems:
  python   → might mean Python 2 (OLD, avoid)
  python3  → definitely Python 3 (what we want)

Always use python3 to be safe.
Or set up an alias (we'll handle this automatically with venv).
```

### 1.4 What NOT to do?
```
❌ Don't install multiple Python versions randomly
❌ Don't use system Python for your projects
   (system Python = the one your OS uses internally)
❌ Don't install packages globally with pip

✅ Always use virtual environments (coming up)
✅ Keep Python version consistent per project
```

---
## 2. VS Code - Your Code Editor
Visual Studio Code (commonly known as VS Code) is a free, lightweight, and highly popular code editor developed by Microsoft.
### 2.1 Why VS Code?
Options you might have heard of:
```
┌─────────────────┬──────────────────────────────────────┐
│ Editor          │ Verdict                              │
├─────────────────┼──────────────────────────────────────┤
│ VS Code         │  Best for beginners + professionals  │
│ PyCharm         │  Great but heavy, paid for full ver  │
│ Vim/NeoVim      │  Powerful but steep learning curve   │
│ Jupyter         │  Good for data science, not backend  │
│ Notepad         │  Please don't                        │
└─────────────────┴──────────────────────────────────────┘
```
We use VS Code. It's free, fast, and used by millions.

### 2.2 Installing VS Code
1. Go to [code.visualstudio.com](https://code.visualstudio.com)
2. Download for your OS
3. Install it
4. Open it

### 2.3 Essential Extensions (Optional)
Open VS Code. Press `Ctrl+Shift+X` (Windows/Linux) or `Cmd+Shift+X` (Mac). This opens the Extensions panel. Search and install each one:

**1. Python (by Microsoft)**
```
What it does:
  - Lets VS Code understand Python code
  - Syntax highlighting (colors your code)
  - Runs Python files
  - IntelliSense (auto-complete as you type)

Search: "Python"
Install: The one by Microsoft (millions of downloads)
```

**2. Pylance (by Microsoft)**
```
What it does:
  - Super-powered Python language support
  - Better auto-complete
  - Type checking as you type
  - Shows you what functions expect as input

Usually auto-installs with Python extension.
If not, search "Pylance".
```

**3. GitLens**
```
What it does:
  - Shows who wrote each line of code
  - Git history inside VS Code
  - Blame annotations
  - Compare file versions

Search: "GitLens"
```

**4. Thunder Client**
```
What it does:
  - Test your APIs without leaving VS Code
  - Like Postman but built into VS Code
  - Send HTTP requests, see responses

Search: "Thunder Client"
```

**5. (Bonus) These are also great:**
```
- "indent-rainbow"    → colorizes indentation (Python needs this)
- "Error Lens"        → shows errors inline on the same line
- "Auto Rename Tag"   → for HTML (you'll occasionally touch it)
- "Prettier"          → code formatting (more for JS but useful)
```

### 2.4 VS Code Settings
Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on Mac). Type "Open Settings JSON". Select it. Add these settings:

```json
{
  "editor.fontSize": 14,
  "editor.tabSize": 4,
  "editor.insertSpaces": true,
  "editor.formatOnSave": true,
  "editor.rulers": [88],
  "python.defaultInterpreterPath": "python3",
  "editor.minimap.enabled": false,
  "files.autoSave": "afterDelay",
  "editor.wordWrap": "on",
  "terminal.integrated.fontSize": 13
}
```

**What these do:**
```
tabSize: 4          → Python standard is 4 spaces per indent
formatOnSave: true  → Auto-format code when you save
rulers: [88]        → Shows a line at 88 chars (Black formatter standard)
autoSave            → Saves your file automatically
```

### 2.5 VS Code Keyboard Shortcuts

| Action                 | Windows/Linux | Mac            |
| ---------------------- | ------------- | -------------- |
| Open terminal          | Ctrl+\`       | Cmd+\`         |
| Open file              | Ctrl+P        | Cmd+P          |
| Command palette        | Ctrl+Shift+P  | Cmd+Shift+P    |
| Save file              | Ctrl+S        | Cmd+S          |
| Find in file           | Ctrl+F        | Cmd+F          |
| Find in ALL files      | Ctrl+Shift+F  | Cmd+Shift+F    |
| Comment/uncomment line | Ctrl+/        | Cmd+/          |
| Duplicate line         | Shift+Alt+↓   | Shift+Option+↓ |
| Move line up/down      | Alt+↑/↓       | Option+↑/↓     |
| Multiple cursors       | Ctrl+Click    | Cmd+Click      |
| Select all occurrences | Ctrl+Shift+L  | Cmd+Shift+L    |
| Format document        | Shift+Alt+F   | Shift+Option+F |
| Go to definition       | F12           | F12            |
| Run Python file        | F5            | F5             |
| Split editor           | Ctrl+\        | Cmd+\          |

**Learn these. They will save you hours every week.**

---
## 3. The Terminal
The terminal is a text-based way to control your computer.
```
Instead of:                    You type:
Click folder → click file  →   cd documents/myproject
Double click program       →   python3 main.py
Create new folder          →   mkdir new_folder
```
As a backend engineer, you'll live in the terminal. Servers don't have graphical interfaces. Just terminal.

### 1.1 Opening the Terminal
```
Windows:
  - Search "Command Prompt" or "PowerShell"
  - Or install Windows Terminal (better, from Microsoft Store)
  - Or use Git Bash (installs with Git)
  - Best: Use VS Code's built-in terminal (Ctrl+`)
```

```
Mac:
  - Search "Terminal" in Spotlight (Cmd+Space)
  - Or install iTerm2 (better terminal app)
  - Or use VS Code's built-in terminal (Cmd+`)
```

```
Linux:
  - Ctrl+Alt+T on most distros
  - Or use VS Code's built-in terminal
```

### 3.2 Essential Terminal Commands

#### Navigation
```bash
# Where am I right now?
pwd
# Output: /home/yourname/documents

# List files and folders here
ls
# Output: projects/  downloads/  notes.txt

# List with details
ls -la

# Go into a folder
cd projects

# Go back one level
cd ..

# Go back two levels
cd ../..

# Go to home directory
cd ~

# Go to exact path
cd /home/yourname/documents/myproject
```

#### Files & Folders
```bash
# Create a folder
mkdir my_project

# Create a file
touch main.py

# Create nested folders
mkdir -p projects/backend/myapp

# Copy a file
cp main.py main_backup.py

# Move/rename a file
mv main.py app.py

# Delete a file (careful — no trash, permanent)
rm main.py

# Delete a folder and everything in it (BE CAREFUL)
rm -rf my_folder/

# Print file contents
cat main.py

# Print first 10 lines
head main.py

# Print last 10 lines
tail main.py
```

#### Running Things
```bash
# Run a Python file
python3 main.py

# Install a package
pip install requests

# See installed packages
pip list

# Clear the terminal screen
clear
```

### 3.3 Terminal Inside VS Code
You don't need to switch between VS Code and Terminal. VS Code has a built-in terminal.

```
Open it:  Ctrl+` (backtick — the key above Tab)

You can have MULTIPLE terminals open at once.
Click the "+" button in the terminal panel.

This is what you'll use 90% of the time.
```

---
## 4. Virtual Environments
The Most Important Concept Here.
A **Python virtual environment** is an isolated workspace that keeps a project's dependencies and libraries separate from your global Python installation and other projects. Using the built-in [Python venv module](https://docs.python.org/3/library/venv.html) prevents version conflicts when different projects require different versions of the same package.

### 4.1 The Problem Without VE
Imagine this:
```
You have 2 projects:

Project A (built in 2022):          Project B (built in 2024):
  Uses Django version 3.2              Uses Django version 5.0
  Uses requests version 2.26           Uses requests version 2.31

These versions are INCOMPATIBLE.
If you install both, they fight each other.
```

**Without virtual environments:**
```
Your computer (global Python)
  ├── Django 3.2  ← Project A needs this
  ├── Django 5.0  ← Project B needs this
  ├── ??? CONFLICT — only one can exist
  └── Everything breaks
```

**With virtual environments:**
```
Your computer
  ├── project_a_env/          ← isolated bubble
  │     ├── Django 3.2        ← only for project A
  │     └── requests 2.26
  │
  └── project_b_env/          ← isolated bubble
        ├── Django 5.0        ← only for project B
        └── requests 2.31

No conflicts. Each project lives in its own world.
```

**Think of virtual environments as:**
- Each project gets its own clean apartment.
- They don't share furniture (packages).
- They don't interfere with each other.

### 4.2 Your First VE
Python’s **built-in `venv` module** comes pre-installed with Python 3.3+ and requires no external downloads to create isolated environments [Python venv documentation](https://docs.python.org/3/library/venv.html).

#### Built-in `venv` vs. Third-Party Tools

|Tool|Best For|Key Advantage|Built-in?|
|---|---|---|---|
|**`venv`**|Standard Python projects|Zero setup; included in the standard library|Yes|
|**[`uv`](https://docs.astral.sh/uv/)**|Speed and modern workflows|Installs Python versions and packages 10–100x faster than `pip`|No|
|**[`conda`](https://docs.conda.io/)**|Data science & ML|Manages non-Python binaries (like CUDA, C/C++ libraries)|No|
### 4.3 Create your VE
Creating a Python virtual environment (`venv`) takes **five quick steps** in your terminal or command prompt.

**Step 1: Create a project folder**
```bash
# Go to where you keep projects
cd ~
mkdir projects
cd projects

# Create your first project folder
mkdir my_first_project
cd my_first_project
```

**Step 2: Create a virtual environment**
```bash
# This creates a folder called "venv" inside your project
python3 -m venv venv #mostly use env

# What this does:
# python3         → use Python 3
# -m venv         → run the venv module
# venv            → name of the environment folder
```

**You'll see a new folder called `env/` appear:**
```python
my_first_project/
└── venv/
    ├── bin/          #( Mac/Linux) - contains Python, pip
    ├── Scripts/      # (Windows) - contains Python, pip
    ├── lib/          # where packages get installed
    └── pyvenv.cfg    # config file
```

**Step 3: Activate the virtual environment**
```bash
# Mac/Linux:
source venv/bin/activate

# Windows (Command Prompt):
venv\Scripts\activate.bat

# Windows (PowerShell):
venv\Scripts\Activate.ps1
```

**After activation, your terminal changes:**
```bash
# Before activation:
yourname@computer:~/projects/my_first_project$

# After activation:
(env) yourname@computer:~/projects/my_first_project$
  ↑
# This (venv) prefix tells you it's active
```

**Step 4: Verify it's using the right Python**
```bash
which python3
# Should show: /home/yourname/projects/my_first_project/venv/bin/python3
# NOT the system Python
```

**Step 5: Deactivate when done**
```bash
deactivate

# Prompt goes back to normal (no venv prefix)
```

### 4.4 The ==🔴Golden Rules== of VE
```
Rule 1: ONE virtual environment per project
        Never share environments between projects

Rule 2: ALWAYS activate before working
        Check for (venv) in your prompt

Rule 3: NEVER commit the venv/ folder to Git
        Add it to .gitignore (we'll cover this)

Rule 4: Install packages ONLY when activated
        If you don't see (venv), don't install

Rule 5: Use venv/ as the folder name
        It's the convention everyone follows
```

---
## 5. `pip` & Package Management
**`pip` is the standard package installer for Python****.** It lets you download, install, update, and remove third-party libraries and dependencies from the [Python Package Index (PyPI)](https://pypi.org/) so you do not have to write everything from scratch.

`pip` = Python's package installer, like an app store, but for Python libraries.

Instead of manually downloading code, you just say: pip install requests. And pip downloads and installs it automatically.

### 5.1 Basic pip Commands
Always activate your venv first before you use `pip`!
If you use **`pip` without `venv`**, packages install globally on your machine. When Project A needs `Django 4.2` and Project B needs `Django 5.1`, installing one overwrites the other and breaks your setup.

Using **`venv` with `pip`** gives each project its own private folder (`site-packages`) so dependencies never collide.
```bash
# Always activate your venv first!
source venv/bin/activate

# Install a package
pip install requests

# Install specific version
pip install requests==2.31.0

# Install minimum version
pip install requests>=2.28.0

# Upgrade a package
pip install --upgrade requests

# Uninstall a package
pip uninstall requests

# List all installed packages
pip list

# Show info about a package
pip show requests

# Search for packages (go to pypi.org instead, it's better)
pip search requests
```

### 5.2 `requirements.txt`
Sharing Your Dependencies.
A **`requirements.txt` file is a plain-text file used in Python projects to list external packages and their versions**, allowing developers to replicate the exact same environment on any machine.

**The problem:**
```
You build a project.
Your friend wants to run it.
How do they know which packages to install?
```

**The solution:** `requirements.txt`
```bash
# Generate requirements.txt from your current environment
pip freeze > requirements.txt
```

**This creates a file like:**
```java
# requirements.txt
requests==2.31.0
fastapi==0.104.1
sqlalchemy==2.0.23
pydantic==2.5.0
uvicorn==0.24.0
```

**Your friend (or server) installs everything with one command:**
```bash
pip install -r requirements.txt
```

### 5.3 `.env` Files
Keeping Secrets Safe.

**Your app will have secrets:**
```
Database password: "super_secret_password"
API key: "sk-abc123..."
Secret key: "random_string_for_jwt"
```

**NEVER put these directly in your code:**
```python
# ❌ WRONG — never do ths
DATABASE_URL = "postgresql://admin:super_secret_password@localhost/mydb"
API_KEY = "sk-abc123..."

# If you push this to GitHub, the whole world sees your secrets
```

**Use `.env` files instead:**
Create a file called `.env` in your project root:
```bash
# .env file
DATABASE_URL=postgresql://admin:super_secret_password@localhost/mydb
API_KEY=sk-abc123...
SECRET_KEY=my_random_jwt_secret
DEBUG=True
```

**Install `python-dotenv`:**
```bash
pip install python-dotenv
```

**Load it in your Python code:**
```python
# main.py
from dotenv import load_dotenv
import os

load_dotenv()  # reads .env file

database_url = os.getenv("DATABASE_URL")
api_key = os.getenv("API_KEY")

print(database_url)  # postgresql://admin:super_secret_password@...
```

**Add `.env` to `.gitignore` so it never gets committed:**
```bash
# .gitignore
venv/
.env
```

Watch [this](https://youtu.be/Y21OR1OPC9A) if you don't understand.

---
## 6. `uv`
**uv** is a fast Python package and project manager written in Rust. It combines tools like `pip`, `pip-tools`, `pipx`, `poetry`, `pyenv`, and `virtualenv` into a single CLI.

| Feature                       | `uv`                                | `Poetry`                                       | `venv` + `pip` ("env")                   |
| ----------------------------- | ----------------------------------- | ---------------------------------------------- | ---------------------------------------- |
| **Primary Role**              | All-in-one project & Python manager | Project & dependency manager                   | Built-in virtual environment & installer |
| **Language / Speed**          | Rust (10–100x faster)               | Python (slower resolution)                     | Python (baseline speed)                  |
| **Lockfile Support**          | Yes (`uv.lock`)                     | Yes (`poetry.lock`)                            | No (uses `requirements.txt`)             |
| **Manages Python Versions**   | Yes (replaces `pyenv`)              | No (requires external Python)                  | No (uses existing Python)                |
| **Standard `pyproject.toml`** | Full PEP 621 standard               | Custom `[tool.poetry]` (plus PEP 621 in v2.0+) | Manual or via `setuptools`               |

### 6.1 Installing `uv`
```Bash
brew install uv
# or
curl -LsSf https://astral.sh/uv/install.sh | sh

uv self update          # update (curl install)
brew upgrade uv         # update (brew install)
```

### 6.2 Project workflow (recommended)
```bash
uv init myproject               # new project
cd myproject
uv add requests                 # add dependency (creates .venv + uv.lock)
uv add --dev pytest ruff        # dev dependency
uv remove requests              # remove
uv sync                         # install from lockfile
uv lock --upgrade               # upgrade all locked versions
uv lock --upgrade-package requests
uv run python main.py           # run in the project env (no activation needed)
uv run pytest
uv tree                         # dependency tree
```

### 6.3 Python versions
```bash
uv python list                  # available/installed
uv python install 3.12          # install a Python
uv python pin 3.12              # write .python-version
uv venv --python 3.12           # create venv with that version
```

### 6.4 `venv`-style / `pip`-compatible workflow
```bash
uv venv                         # creates .venv
source .venv/bin/activate
uv pip install requests
uv pip install -r requirements.txt
uv pip freeze
uv pip compile requirements.in -o requirements.txt
uv pip sync requirements.txt
```

### 6.5 Scripts and tools
```bash
uv run script.py                        # run a script
uv add --script script.py requests      # inline script dependencies
uvx ruff check .                        # run a tool without installing (like pipx run)
uv tool install ruff                    # install a CLI tool globally
uv tool list
uv tool upgrade --all
```

### 6.6 Build/publish
```bash
uv build
uv publish
```

### 6.7 Golden Rules for `uv`
To get the most out of **uv**, treat it as an end-to-end project orchestrator rather than just a faster `pip`. Following these core practices prevents environment drift, broken lockfiles, and bloated repositories.

#### 1. Project & Dependency Management
- **Use `uv add` and `uv remove` instead of `uv pip install`:** For structured projects, always manage dependencies through and . Using `uv pip install` modifies the virtual environment directly without updating your `pyproject.toml` or `uv.lock`, breaking reproducibility.
- **Commit `uv.lock` to version control:** Always check `uv.lock` into Git alongside `pyproject.toml`. Because `uv.lock` is cross-platform, it guarantees identical dependency versions across macOS, Linux, and Windows.
- **Pin your Python version with `.python-version`:** Run `uv python pin 3.12` (or your target version) so `uv` automatically downloads and uses the exact same Python interpreter for everyone on the project.

#### 2. Execution & Environment Hygiene

- **Run everything through `uv run`:** Avoid manually activating `.venv` in your terminal. Running `uv run pytest` or `uv run main.py` automatically ensures your virtual environment is created, synced with `uv.lock`, and active for that command.
- **Never commit `.venv`:** Keep `.venv/` in your `.gitignore` (which `uv init` does by default). Because `uv` caches packages globally and links them near-instantaneously, recreating `.venv` with `uv sync` takes milliseconds.
- **Keep `uv pip` strictly for legacy workflows:** Reserve the `uv pip` interface for existing projects that are locked into `requirements.txt` files or CI pipelines you cannot yet migrate to `pyproject.toml`.

##### 3. CLI Tools & Standalone Scripts

- **Use `uvx` for global CLI tools:** Never install linters, formatters, or CLI utilities (like `ruff`, `black`, or `httpie`) into your global Python or inside project dependencies unless your team requires a pinned version. Run them ephemerally with `uvx ruff check`.
- **Use inline metadata for single-file scripts:** For standalone scripts outside a project, run `uv add --script script.py requests` to embed dependencies directly into the script header, then execute it anywhere with `uv run script.py`.

#### 4. Production & CI/CD

- **Enforce strict lockfile syncing in CI/Docker:** Always deploy using `uv sync --frozen` (or `--locked`). This tells `uv` to fail immediately if `uv.lock` is out of sync with `pyproject.toml`, preventing unexpected dependency resolution in production.

---
## 7. `Poetry`
Modern Dependency Management.
[Poetry](https://python-poetry.org/) is a tool for **dependency management** and **packaging** in Python. It replaces older files like `setup.py`, `requirements.txt`, `setup.cfg`, and `Pipfile` with a single `pyproject.toml` configuration file.
### 7.1 Why `Poetry` When We Have `pip`?
`pip` + `requirements.txt` problems:
```
  ❌ No separation of dev vs production dependencies
  ❌ requirements.txt can get out of sync
  ❌ No dependency conflict resolution
  ❌ No built-in virtual env management
  ❌ Versions can be loose/unpredictable
```
Poetry solves ALL of this. Industry is moving toward Poetry. Many companies use it.

Poetry advantages:
```
  ✅ Automatic virtual environment management
  ✅ Separates dev and production dependencies
  ✅ Lock file (exact reproducible installs)
  ✅ Dependency conflict detection
  ✅ Clean project structure (pyproject.toml)
  ✅ One tool to rule them all
```
**Note:** Poetry ==🔴must be installed globally==.

### 7.2 Installing `Poetry`
```bash
# Mac/Linux:
curl -sSL https://install.python-poetry.org | python3 -

# Apply the Changes - Mac
source ~/.zshrc
```

```bash
# Windows (PowerShell):
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | python -
```

### 7.3 The Recommended ==🟢Alternative==: Using `Pipx` (Mac)
The official documentation prefers using `pipx` to manage standalone Python applications like Poetry. It isolates the package in its own environment while still utilizing Homebrew safely.

Install `pipx` via `Homebrew`:
```bash
brew install pipx
```

Configure your shell PATH variables:
```bash
pipx ensurepath
```
Restart your terminal window.

Install Poetry via pipx:
```bash
pipx install poetry
```

```bash
# Verify installation:
poetry --version
# Output: Poetry (version 1.7.x)
```

### 7.4 Using `Poetry`

**Start a new project:**
```bash
# Create new project
poetry new my_backend_project
```

**OR use `poetry` in an existing project:**
```bash
cd my_existing_project
poetry init
# Poetry asks you questions, creates pyproject.toml
```

**The structure `poetry` creates:**
```bash
# Structure created:
my_backend_project/
├── pyproject.toml   ← the main config file (replaces requirements.txt)
├── README.md
├── my_backend_project/
│   └── __init__.py
└── tests/
    └── __init__.py
```

**The `pyproject.toml` file:**
The file in **Poetry** serves as the single, centralized configuration file used to **manage project dependencies, declare metadata, and configure build environments**. It replaces legacy configuration files like `setup.py`, `requirements.txt`, and `setup.cfg` into a standardized, modern format.

```toml
[tool.poetry]
name = "my-backend-project"
version = "0.1.0"
description = "My first backend project"
authors = ["Your Name <you@email.com>"]

[tool.poetry.dependencies]
python = "^3.12"
fastapi = "^0.104.1"
sqlalchemy = "^2.0.23"

[tool.poetry.group.dev.dependencies]
pytest = "^7.4.0"
black = "^23.0.0"
ruff = "^0.1.0"
```

**Highly Recommended Mac Optimization:**
By default, [Poetry Documentation](https://python-poetry.org/docs/configuration/) states that environments are created globally in your system's cache folder (`~/Library/Caches/pypoetry`).

To keep your project clean and make it easier for code editors like **VS Code** or **PyCharm** to find your Python interpreter, run this command **before** creating your environment:
```bash
poetry config virtualenvs.in-project true
```
This forces Poetry to build the environment right inside your project directory in a hidden folder called `.venv`.

Or you can just create a virtual environment with `.env` method.

**Installing packages with Poetry:**
```bash
# Add a production dependency
poetry add fastapi

# Add with specific version
poetry add fastapi@0.104.1

# Add a dev-only dependency (testing, linting tools)
poetry add --group dev pytest

# Remove a package
poetry remove requests
```

```bash
# Install all dependencies (like pip install -r requirements.txt)
poetry install

# Update all packages
poetry update
```

```bash
# Activate Poetry's virtual environment
source <(poetry env activate)
# Now you're inside the venv
```

**Running your code with Poetry:**
```bash
# Run Python
python main.py # copy the code below

# OR run without activating
poetry run python main.py
poetry run pytest
```

```python title:main.py
print("Hello World!") # copy this to your main.py
```

**The lock file:**
```bash
# Poetry creates poetry.lock automatically
# This file locks EXACT versions of all packages
# Commit this to Git — teammates get identical environments

my_project/
├── poetry.toml.      ← commit this
├── pyproject.toml    ← commit this
└── poetry.lock       ← commit this
```

### 7.5 pip vs Poetry
| Feature                    | Pip                                          | Poetry                                                 |
| -------------------------- | -------------------------------------------- | ------------------------------------------------------ |
| **Primary Role**           | Package Installer                            | Project & Dependency Manager                           |
| **Virtual Environments**   | None; requires external tools (e.g., `venv`) | Automatic; creates and manages them for you            |
| **Dependency Resolution**  | Minimal; can lead to version conflicts       | Advanced; auto-checks compatibility and locks versions |
| **Configuration File**     | Plain text `requirements.txt`                | Structured `pyproject.toml`                            |
| **Packaging & Publishing** | Not supported directly                       | Supported out-of-the-box                               |

When to Use Which?
```
Use pip + venv when:
  - Learning/personal projects
  - Quick scripts
  - The project already uses requirements.txt
  - Working on a team that uses pip
```

```
Use Poetry when:
  - New professional projects
  - Team projects (ensures everyone has same deps)
  - When you need dev/prod dependency separation
  - When you want modern tooling
```
**Reality:** You'll encounter BOTH in jobs. Know both. We'll primarily use Poetry going forward.

---
## 8. How to Read Official Documentation?
This Skill is More Valuable Than Any Tutorial.
Tutorials get outdated. Documentation is always current.
Senior engineers read docs constantly. Junior engineers avoid docs and get stuck.
The difference in your growth speed is massive.

### 8.1 The Main Docs You'll Visit Constantly

| Technology | Documentation URL |
|-----------|-----------------|
| Python | [docs.python.org/3/](https://docs.python.org/3/) |
| FastAPI | [fastapi.tiangolo.com](https://fastapi.tiangolo.com) |
| Django | [docs.djangoproject.com](https://docs.djangoproject.com) |
| SQLAlchemy | [docs.sqlalchemy.org](https://docs.sqlalchemy.org) |
| Pydantic | [docs.pydantic.dev](https://docs.pydantic.dev) |
| pytest | [docs.pytest.org](https://docs.pytest.org) |
| Docker | [docs.docker.com](https://docs.docker.com) |
| PostgreSQL | [postgresql.org/docs/](https://postgresql.org/docs/) |
| Redis | [redis.io/docs/](https://redis.io/docs/) |

---
### 8.2 How to Read Documentation Effectively
```
Step 1: Start with "Getting Started" or "Quickstart"
        Get something running fast.
        Don't read everything first.

Step 2: Understand the structure
        Most docs have:
        - Tutorial (follow along)
        - How-to guides (specific tasks)
        - Reference (every function/class)
        - Explanation (concepts)

Step 3: Use search (Ctrl+F or the search bar)
        You rarely read docs top to bottom.
        Search for what you need.

Step 4: Read the function signature carefully
        def get_user(user_id: int, db: Session) -> User:
        This tells you: inputs, types, return value

Step 5: Look at examples
        Most good docs have code examples.
        Copy, run, modify, understand.

Step 6: Check the version
        Make sure you're reading docs for YOUR version.
        Python 3.12 docs ≠ Python 3.8 docs
```

### 8.3 Practical Exercise
1. Go to [docs.python.org/3/](https://docs.python.org/3/)
2. Find the documentation for the "list" type
3. Find what the `.append()` method does
4. Find what the `.sort()` method does and its parameters
5. Find the "string" methods documentation

**This is a skill you practice, not learn once.**

---
## 9. Python Project Structure
A modern Python project separates its **source code, tests, documentation, and configuration** into distinct directories, using `pyproject.toml` as the central hub for project metadata and dependencies.

Every project you build should look like this:
```python title:project_structure.py
my_project/
│
├── .env              ← secrets (NEVER commit)
├── .env.example      ← template without real values (commit this)
├── .gitignore        ← tells git what to ignore
├── pyproject.toml    ← Poetry config
├── poetry.lock       ← locked dependencies (commit)
├── README.md         ← project description
│
├── src/                    ← your actual code
│   └── my_project/
│       ├── __init__.py
│       └── main.py
│
└── tests/                  ← your tests
    ├── __init__.py
    └── test_main.py
```

---
## Hands-On Practice
Let's actually set up your first proper project:
```bash
# 1. Create your projects directory
mkdir ~/projects
cd ~/projects

# 2. Create your first project
mkdir hello_backend
cd hello_backend

# 3. Create a virtual environment
python3 -m venv venv

# 4. Activate it
source venv/bin/activate    # Mac/Linux
# venv\Scripts\activate     # Windows

# 5. Verify (you should see (venv) in prompt)
which python3

# 6. Install your first package
pip install requests

# 7. Create your first Python file
touch main.py

# 8. Open in VS Code
code .

# 9. Write this in main.py:
```

```python
# main.py
import requests

response = requests.get("https://api.github.com")

print(f"Status Code: {response.status_code}")
print(f"Response: {response.json()}")
```

```bash
# 10. Run it
python3 main.py

# 11. Save your dependencies
pip freeze > requirements.txt

# 12. Check what's in it
cat requirements.txt

# 13. Deactivate when done
deactivate
```
**If you see a status code and JSON response, your environment works perfectly.** 

---
## Visual Summary
```
┌─────────────────────────────────────────────────────┐
│           YOUR DEVELOPMENT ENVIRONMENT              │
│                                                     │
│  ┌─────────────────────────────────────────────┐    │
│  │  VS Code (where you write code)             │    │
│  │    ├── Python extension                     │    │
│  │    ├── Pylance                              │    │
│  │    ├── GitLens                              │    │
│  │    └── Thunder Client                       │    │
│  └─────────────────────────────────────────────┘    │
│                      │                              │
│  ┌─────────────────────────────────────────────┐    │
│  │  Terminal (where you run things)            │    │
│  │    ├── Navigate folders (cd, ls, mkdir)     │    │
│  │    ├── Run Python (python3 main.py)         │    │
│  │    └── Manage packages (pip/poetry)         │    │
│  └─────────────────────────────────────────────┘    │
│                      │                              │
│  ┌─────────────────────────────────────────────┐    │
│  │  Virtual Environment (isolated bubble)      │    │
│  │    ├── Its own Python                       │    │
│  │    ├── Its own packages                     │    │
│  │    └── Separate per project                 │    │
│  └─────────────────────────────────────────────┘    │
│                      │                              │
│  ┌─────────────────────────────────────────────┐    │
│  │  Package Management                         │    │
│  │    ├── pip (basic, always available)        │    │
│  │    ├── Poetry (modern, professional)        │    │
│  │    └── requirements.txt / pyproject.toml    │    │
│  └─────────────────────────────────────────────┘    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---
## Knowledge Check
1. What command creates a virtual environment?
2. How do you activate it on your OS?
3. How do you know if a virtual environment is active?
4. What command saves your dependencies to a file?
5. What command installs from that file?
6. Why should you NEVER commit the venv/ folder?
7. What is .env used for?
8. Why is Poetry better than plain pip?
9. What VS Code shortcut opens the terminal?
10. What does pip freeze do?

---
## How This Connects to Your Future Work
Every single project you build will:
- Have a virtual environment
- Use Poetry or pip for packages
- Have a .env file for secrets
- Have `.gitignore` protecting secrets
- Be opened and edited in VS Code
- Be run from the terminal

---
This phase setup is something you'll do
on day 1 of every new job, every new project,
every new server you configure.
Getting this right NOW saves you pain FOREVER.

---