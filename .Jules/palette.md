## 2025-05-15 - Notebook Hygiene vs Diff Limits
**Learning:** In Jupyter Notebook projects, maintaining clean repository state by clearing outputs is a critical hygiene rule. This rule takes precedence over the Palette persona's standard 50-line diff limit constraint, as committing large JSON outputs can clutter the repository history.
**Action:** Always clear notebook outputs using `jupyter nbconvert` before committing, even if the resulting diff significantly exceeds 50 lines.
