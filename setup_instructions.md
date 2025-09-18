# 🚀 Setup Instructions

## For Team Members

### Step 1: Prerequisites
Make sure you have the following installed:
- **Conda** - Download and install from the official website
  - **Windows (Command Prompt)**: [Miniconda for Windows](https://docs.conda.io/en/latest/miniconda.html#windows-installers)
  - **Windows (PowerShell)**: [Miniconda for Windows PowerShell](https://docs.conda.io/en/latest/miniconda.html#windows-installers)
  - **macOS**: [Miniconda for macOS](https://docs.conda.io/en/latest/miniconda.html#macos-installers)
  - **Linux**: [Miniconda for Linux](https://docs.conda.io/en/latest/miniconda.html#linux-installers)
- Git

### Step 2: Clone and Setup
```bash
# Clone the repository
git clone <your-repo-url>
cd python-setup-test

# Create the conda environment
conda env create -f environment.yml

# Activate the environment
conda activate python-setup-test

# Start Jupyter Notebook
jupyter notebook
```

### Step 3: Run the Tests
1. Open `Python_Setup_Test.ipynb`
2. Run all cells (Cell → Run All)
3. Watch the magic happen! ✨

## For Repository Owners

### Step 1: Customize
1. Edit `environment.yml` to add/remove packages
2. Modify `Python_Setup_Test.ipynb` to add custom tests
3. Update this README with your specific instructions

### Step 2: Deploy
1. Push to GitHub
2. Share the repository URL with your team
3. Provide the setup instructions above

## Troubleshooting

### If conda command not found:
```bash
# Add conda to PATH (add to ~/.bashrc or ~/.zshrc)
export PATH="$HOME/miniconda3/bin:$PATH"
```

### If environment creation fails:
```bash
# Remove existing environment
conda env remove -n python-setup-test

# Create fresh environment
conda env create -f environment.yml
```

### If packages fail to import:
```bash
# Check installed packages
conda list

# Reinstall specific package
conda install package-name
```

## Success Criteria

✅ All cells run without errors  
✅ Beautiful visualizations appear  
✅ ML model trains successfully  
✅ LLM demo generates text  
✅ No import errors  

If all tests pass, your Python setup is perfect! 🎉
