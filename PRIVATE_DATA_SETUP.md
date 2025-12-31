# Private Data Analysis Setup

This guide explains how to use this repository for your own file share analysis while keeping your data private.

## Quick Start

1. **Create your private data directory:**
   ```bash
   mkdir -p private_data/input
   mkdir -p private_data/output
   ```

2. **Add your data files** to `private_data/input/`
   - These files are automatically git-ignored
   - They will NEVER be committed to the repository

3. **Run your analysis** using the notebooks in `functions/`

4. **Output goes to** `private_data/output/`

## Directory Structure

```
fileshareanalysis/
├── private_data/           ← YOUR DATA GOES HERE (git-ignored)
│   ├── input/              ← Put your source files here
│   └── output/             ← Analysis results go here
├── functions/              ← Analysis notebooks and scripts
└── output/                 ← Example/template outputs
```

## Verifying Your Setup

Run this quick test to confirm your private data is protected:

```bash
# Create a test file
echo "test data" > private_data/test.txt

# Check git status - the file should NOT appear
git status

# If you see "nothing to commit" or no mention of private_data, you're good!
```

## What's Protected

The `.gitignore` protects:
- `private_data/` - Your personal data directory
- `my_data/` - Alternative data directory
- `data/` - Another alternative
- `*.csv`, `*.xlsx`, `*.feather` - Common data file formats
- Jupyter checkpoints and temporary files

## Using the Analysis Notebooks

1. Copy a notebook from `functions/`
2. Modify the input path to point to `private_data/input/your_file`
3. Modify the output path to `private_data/output/`
4. Run your analysis

Your data stays local and private!
