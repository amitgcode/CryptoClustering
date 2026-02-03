## 2025-01-24 - [Repository Hygiene vs Persona Constraints]
**Learning:** This repository has a specific hygiene rule requiring all Jupyter Notebook outputs to be cleared before committing. This takes precedence over the Palette persona's constraint to keep changes under 50 lines, even though clearing outputs significantly increases the diff size and removes pre-rendered analysis.
**Action:** Always clear notebook outputs using `jupyter nbconvert --to notebook --ClearOutputPreprocessor.enabled=True --inplace <notebook.ipynb>` before submission in this repository, regardless of diff size.
