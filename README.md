# Binaries Repository

A collection of compiled binaries for various tools and utilities.


## Running Binaries

You have two main options to run the binaries:

### 1. Make the binaries globally accessible by adding this repo to your `PATH`

#### Linux / macOS (bash/zsh)

```bash
# Suppose your repository is at ~/binaries
echo 'export PATH="$HOME/binaries/bin:$PATH"' >> ~/.bashrc

# or for zsh
echo 'export PATH="$HOME/binaries/bin:$PATH"' >> ~/.zshrc

# Apply the changes
source ~/.bashrc   # or, exec zsh
```

#### Windows (PowerShell)

1. Open **System Properties → Environment Variables → Path → Edit**.
2. Add the full path to your repository, e.g., `C:\Users\YourName\binaries`.
3. Open a new PowerShell or Command Prompt window.
4. Run any binary in the repo directly by name:

```powershell
mytool.exe [arguments]
othertool.exe [arguments]
```

Now all binaries in this repository can be executed from anywhere.


### 2. Run binaries directly from the repository

You can also run a binary without modifying the `PATH` by specifying its path:

In Linux/macOS
```bash
~/binaries/bin/mytool [arguments]
```

In Windows
```powershell
C:\Users\YourName\binaries\bin\mytool.exe [arguments]
```


## Adding New Binaries

1. Compile or download the binary.
2. Place it in the repository folder.
3. Ensure it has executable permissions (Linux/macOS):
```bash
chmod +x bin/mytool
```
4. If you are using the `PATH` method, you can now run it from anywhere.


## Notes

- Keep the binaries organized by naming convention.
- Using the `PATH` method avoids moving binaries and keeps the repo structure intact.
- For Linux/macOS, ensure your shell config (`~/.bashrc` or `~/.zshrc`) includes the correct path to the repository.


This setup allows you to maintain a centralized collection of binaries while making them globally accessible on your system.
