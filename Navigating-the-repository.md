# Some details about how the repository is organized

## Branches
- `main` branch: For big milestones. Things that should be integrated into any adjustments we make going forward.
- `dcr-#` branches: These are draft branches that have not been merged into main yet. These reflect addressing some particular open issue (set of tasks) but are not yet completed. These should eventually be merged into main with a pull request.

# File structure
- `assets/`: This directory should contain images, bibliography files, IRB protocol documents, feedback and memos, etc. This directory contains assets or materials that are used for the study but are not the main manuscript document or code files itself.
- `out/`: This directory should contain PDF or HTML documents with any output from code we compile to present to others. This includes files for slides for presentations and the manuscript files.
- `src/`: This directory should contain any code scripts (e.g., `R`, `Python`, `Julia`, whatever) that are compiled and executed to perform an analysis or any compilable scripts (i.e., `Quarto`) to produce the text of the manuscript.
- `renv/` or `poetry`: This directory should contain the `REnvironment` or `Poetry` environment information such as cached libraries used for analyses.
- `*.lock`: This file will contain up-to-date information about the libraries relied upon for the project as well as information about the versions of those documents. Should be one for whichever coding language we are using such as `renv` or `poetry`.
- `readme.md`: This file should contain the README information to report the basic status of the project's repository, a brief description of the repository, as well as a link to this WIKI.