# Python for Data Science

My practice notebooks and projects while learning data science with Python.

## Folder structure

```
python-for-data-science/
├── 01-python-basics/
├── 02-oop/
├── 03-numpy/
├── 04-pandas/
├── 05-matplotlib/
├── 06-seaborn/
├── 07-projects-and-case-studies/
├── README.md
└── .gitignore
```

## What each folder is for

| Folder | What goes inside |
|---|---|
| `01-python-basics` | Python basic tasks: variables, data types, conditions, loops, functions, lists, tuples, sets, dictionaries, strings, file handling, error handling |
| `02-oop` | Object-oriented programming: classes, objects, constructors, inheritance, polymorphism, encapsulation |
| `03-numpy` | NumPy: arrays, indexing, slicing, operations, broadcasting, reshaping, random numbers, statistics |
| `04-pandas` | pandas: Series, DataFrames, reading and writing data, selecting, filtering, cleaning, groupby, merge and join |
| `05-matplotlib` | matplotlib: line, bar, scatter, histogram and pie plots, subplots, styling |
| `06-seaborn` | seaborn: statistical plots, heatmaps, pair plots, styling |
| `07-projects-and-case-studies` | Bigger work that joins all topics: one folder per project or case study |

## Notebook naming

- Start with a number so the files stay in order: `01_variables.ipynb`, `02_loops.ipynb`
- Use lowercase letters and underscores, with no spaces
- One topic per notebook

## Setup

1. Create a virtual environment:
   ```
   python3 -m venv ~/jupyter-env
   source ~/jupyter-env/bin/activate
   ```
2. Install the packages:
   ```
   pip install ipykernel numpy pandas matplotlib seaborn
   ```
3. Open the notebooks in VS Code and select the `jupyter-env` kernel.

## Good habits

- Run **Restart and Run All** before every commit to check that the notebook works from top to bottom.
- Use **Clear All Outputs** before committing if the results are not needed on GitHub.
- Write short Markdown notes at the top of each notebook.
- Commit often with clear messages, for example `add numpy indexing notebook`.
- Keep datasets small. For large files, add a link to the source instead.

## Progress

- [ ] Python basics
- [ ] OOP
- [ ] NumPy
- [ ] pandas
- [ ] matplotlib
- [ ] seaborn
- [ ] Projects and case studies
