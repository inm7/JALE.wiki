This guide walks you through the steps to set up Python and manage virtual environments using `pyenv` and `pyenv-virtualenv` on **macOS** and **Linux**.

---

## Prerequisites

Before you start, ensure you have the following installed:

### Common Requirements (macOS and Linux)

- **Git**: Required for installing `pyenv`.
- **curl or wget**: Used to fetch the installation script.

### macOS

- **Homebrew**: Install Homebrew if not already installed:
  ```bash
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```
  Follow the instructions provided by the Homebrew installer to add `brew` to your path.


- Install required dependencies:
  ```bash
  brew install openssl readline sqlite3 xz zlib tcl-tk git
  ```

### Linux (Debian/Ubuntu-based systems)

- Install build dependencies:
  ```bash
  sudo apt update && sudo apt install -y \
      make build-essential libssl-dev zlib1g-dev \
      libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
      libncurses5-dev libncursesw5-dev xz-utils tk-dev \
      libffi-dev liblzma-dev python-openssl git
  ```

---

## Step 1: Install `pyenv`

1. Run the following command to install `pyenv`:

   ```bash
   curl https://pyenv.run | bash
   ```

   Alternatively, use `wget`:

   ```bash
   wget -qO- https://pyenv.run | bash
   ```

2. Find out which configuration file your shell is loading. Most of the time its either `~/.bashrc` or `~/.zshrc`.

   ```bash
   find ~/.bashrc
   ```

   ```bash
   find ~/.zshrc
   ```

   Most likely one of these commands will output a path and the other an error.

2. Run the command corresponding to your shell configuration file. (`~/.bashrc`, `~/.zshrc`, etc.):

   ```bash
   echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
   echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
   echo 'eval "$(pyenv init --path)"' >> ~/.bashrc
   echo 'eval "$(pyenv init -)"' >> ~/.bashrc
   ```

   ```bash
   echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
   echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
   echo 'eval "$(pyenv init --path)"' >> ~/.zshrc
   echo 'eval "$(pyenv init -)"' >> ~/.zshrc
   ```

3. Reload your shell:

   ```bash
   exec $SHELL
   ```

4. Verify the installation:

   ```bash
   pyenv --version
   ```

---

## Step 2: Install `pyenv-virtualenv`

1. Install the `pyenv-virtualenv` plugin:

   ```bash
   git clone https://github.com/pyenv/pyenv-virtualenv.git $(pyenv root)/plugins/pyenv-virtualenv
   ```

2. Add the following line to your shell configuration file (`~/.bashrc`, `~/.zshrc`, etc.):

   ```bash
   eval "$(pyenv virtualenv-init -)"
   ```

3. Reload your shell:

   ```bash
   exec $SHELL
   ```

4. Verify the installation:

   ```bash
   pyenv virtualenv --version
   ```

---

## Step 3: Install Python Versions

1. List all available Python versions:

   ```bash
   pyenv install --list
   ```

2. Install a specific Python version:

   ```bash
   pyenv install <version>
   ```

   Example:

   ```bash
   pyenv install 3.11.5
   ```

3. Set the global Python version:

   ```bash
   pyenv global <version>
   ```

   Example:

   ```bash
   pyenv global 3.11.5
   ```

4. Verify the installed Python version:

   ```bash
   python --version
   ```

---

## Step 4: Create and Use Virtual Environments

1. Create a virtual environment:

   ```bash
   pyenv virtualenv <python-version> <env-name>
   ```

   Example:

   ```bash
   pyenv virtualenv 3.11.5 myenv
   ```

2. Activate the virtual environment:

   ```bash
   pyenv activate <env-name>
   ```

   Example:

   ```bash
   pyenv activate myenv
   ```

3. Deactivate the virtual environment:

   ```bash
   pyenv deactivate
   ```

4. List all virtual environments:

   ```bash
   pyenv virtualenvs
   ```

5. Remove a virtual environment:

   ```bash
   pyenv uninstall <env-name>
   ```

---

## Step 5: Using Local Python Versions and Virtual Environments

1. Set a local Python version or virtual environment for a specific project directory:

   ```bash
   pyenv local <version-or-env>
   ```

   Example:

   ```bash
   pyenv local myenv
   ```

2. This creates a `.python-version` file in the directory, which `pyenv` uses to determine the Python version or environment.

---

## Troubleshooting

### macOS Specific Issues
- If you encounter build issues, ensure the following are installed via Homebrew:
  ```bash
  brew install openssl readline sqlite3 xz zlib
  ```

- If you use macOS with M1/M2 chips, consider setting additional flags when installing Python:
  ```bash
  CFLAGS="-I$(brew --prefix openssl)/include" \
  LDFLAGS="-L$(brew --prefix openssl)/lib" \
  pyenv install <version>
  ```

### Linux Specific Issues
- If you encounter build issues while installing Python, ensure all required dependencies (listed in prerequisites) are installed.

---

With this setup, you can easily manage multiple Python versions and virtual environments for your projects. 🎉