 [![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]
# Programming Project: Galaxy-Crash - Slides

This repository contains the slides for our programming project *Galaxy-Crash* as well as a short announcement.

Compiled Slides: [Slides.pdf](https://raw.githubusercontent.com/SCTeaching-NBody/ProgrammingProject_Slides/gh-pages/main.pdf)

## Dependencies

Since we use the LaTex package [minted](https://ctan.org/pkg/minted?lang=en), the Python package [Pygments](https://pypi.org/project/Pygments/) is required to compile our slides.

Pygments is used by minted via `latexminted`, so the slides have to be compiled with `-shell-escape` (e.g. `latexmk -pdf -shell-escape main.tex`).

## Template

The slides use the IPVS beamer template by Prof. Dr. Dirk Pflüger (`style/` and `logos/`, copied unmodified from the template repository). Everything that is specific to these slides (title page with all authors, license badge, colour aliases, packages used by the content) lives in `style/compat.tex`.

## Licence
This work is licensed under a
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg

