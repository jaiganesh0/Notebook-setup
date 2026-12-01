# Day 1 - Task 1: Conda and Jupyter Notebook setup

Follow these steps in order (Windows: use **Anaconda Prompt**; macOS/Linux: normal terminal).

## 1. Install Conda (Miniconda)
1. Download Miniconda from https://docs.conda.io/en/latest/miniconda.html
2. Run the installer (Just Me, default location).
3. Open a NEW terminal and verify:
```
conda --version
conda info
```

## 2. Create a fresh virtual environment
```
conda create -n ai-day1 python=3.11 -y
conda activate ai-day1
python --version
```

## 3. Install the data-science stack + JupyterLab
```
conda install -c conda-forge numpy pandas matplotlib seaborn scikit-learn jupyterlab ipykernel -y
```

## 4. Register the environment as a Jupyter kernel
```
python -m ipykernel install --user --name ai-day1 --display-name "Python (ai-day1)"
jupyter kernelspec list
```

## 5. Boot JupyterLab
```
jupyter lab
```
A browser tab opens at http://localhost:8888/lab . Open `verify_environment.ipynb`,
choose the kernel **Python (ai-day1)** and run all cells.

## 6. Export the environment (reproducibility)
```
conda env list
conda env export --from-history > environment.yml
```
Anyone can now recreate it with `conda env create -f environment.yml`.

## Screenshot checklist (take these on your own machine)
- Terminal showing `conda --version`, `conda env list` (ai-day1 listed) and `conda list | findstr numpy` (or grep).
- JupyterLab open with `verify_environment.ipynb` after Run All (outputs visible).
