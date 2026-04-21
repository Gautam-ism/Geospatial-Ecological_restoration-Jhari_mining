# Contributing to This Repository

Thank you for your interest in contributing! This is a research code repository
associated with a paper submitted to *Ecological Indicators*. Contributions that
improve reproducibility, fix bugs, or extend the methodology are welcome.

---

## How to Contribute

### 1. Fork & Clone
```bash
git clone https://github.com/YOUR_USERNAME/Geospatial-Ecological_restoration-Jhari_mining.git
cd Geospatial-Ecological_restoration-Jhari_mining
```

### 2. Create a Branch
```bash
git checkout -b fix/notebook-name-bug
# or
git checkout -b feature/add-new-index
```

### 3. Make Changes & Test
- Run affected notebooks end-to-end in Google Colab before committing
- Ensure notebook outputs are cleared before committing (`Kernel → Restart & Clear Output`)

### 4. Commit with a Clear Message
```bash
git commit -m "Fix: correct normalization in 03_Normalization_0_to_1.ipynb"
git commit -m "Add: NDWI layer support in preprocessing stage"
```

### 5. Push & Open a Pull Request
```bash
git push origin your-branch-name
```
Then open a PR on GitHub using the provided template.

---

## Reporting Issues

Use [GitHub Issues](https://github.com/Gautam-ism/Geospatial-Ecological_restoration-Jhari_mining/issues) for:
- 🐛 Bugs in notebooks (include notebook name, cell number, and error message)
- 💡 Suggestions for methodology improvements
- ❓ Questions about data or setup

---

## Code Style Guidelines

- **Notebook cells**: Keep each cell focused on one task; add a markdown title cell above code blocks
- **Comments**: Explain non-obvious GEE operations, threshold choices, and spatial parameters
- **Variable names**: Use descriptive names (e.g., `ndvi_mean_threshold` not `t`)
- **Drive paths**: Use constants at the top of each notebook for all file paths
- **Suppress warnings**: Use `warnings.filterwarnings('ignore')` only where documented

---

## Contact

For questions about the research methodology:
📧 [gaukrgau@gmail.com](mailto:gaukrgau@gmail.com)
