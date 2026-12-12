# Powerlifting: Global Participation and Strength Development

**Author:** Emma Nilsen Granly  
**Institution:** UiT The Arctic University of Norway  
**Course:** HEL-8048 – Programming  
**Semester:** Autumn 2026  
**Programming language:** Python  
**License:** MIT  

## Project overview

Inspired by my personal interest in powerlifting, this project explores geographical participation, historical development and strength performance using publicly available competition data.

The project demonstrates practical applications of Python programming, data processing, API integration, functional abstraction, statistical analysis, customized visualization and automated reporting.

### Research questions

1. How does recorded powerlifting participation vary geographically after accounting for population size?
2. How has participation developed over time across equipment categories, federations and sexes?
3. How does strength performance vary by sex, bodyweight, weight class and competition year within IPF Classic powerlifting?

## Data sources

| Source | Application |
|---|---|
| [OpenPowerlifting](https://openpowerlifting.gitlab.io/opl-csv/bulk-csv.html) | Public competition records, snapshot 7 November 2026 |
| [World Bank API](https://data.worldbank.org/indicator/SP.POP.TOTL) | Population data retrieved programmatically for geographical comparisons |
| [International Powerlifting Federation](https://www.powerlifting.sport/) | Competition rules, weight classes and historical context |

The incomplete 2026 competition year is excluded. The original dataset must be downloaded separately due to its size.

## Repository structure

| File or directory | Description |
|---|---|
| `Powerlifting_Analysis.ipynb` | Data preparation, statistical analysis and visualization |
| `Pdf_HTML_Report.ipynb` | Automated HTML and PDF report generation |
| `Powerlifting_Interactive_Explorer.html` | Interactive visualizations and analytical findings |
| `Powerlifting_Project_Report.pdf` | Methodological justification, visualization choices and limitations |
| `.powerlifting_results/` | Intermediate analysis results |
| `.vscode/` | Visual Studio Code configuration |
| `ReadMe.md` | Project documentation |

## Explore the results

- [Interactive HTML Explorer](Powerlifting_Interactive_Explorer.html): Seven visualization sections, numerical findings, interactive geographical exploration and athlete name search. Download and open in a web browser.
- [Academic PDF Report](Powerlifting_Project_Report.pdf): Justification of analytical methods, statistical choices, visualization design and interpretation.

The two reports complement each other: the HTML presents the findings, while the PDF explains the scientific and methodological decisions.

## Software and packages

The project was developed using Python 3.14, Visual Studio Code, Jupyter Notebook and uv.

| Package | Application |
|---|---|
| [Pandas](https://pandas.pydata.org/docs/) | Data processing |
| [NumPy](https://numpy.org/doc/) | Numerical calculations |
| [Requests](https://requests.readthedocs.io/) | API integration |
| [SciPy](https://docs.scipy.org/doc/scipy/) | Statistical analysis |
| [Matplotlib](https://matplotlib.org/stable/) | Static visualizations |
| [Plotly](https://plotly.com/python/) | Interactive visualizations |
| [ReportLab](https://docs.reportlab.com/) | PDF generation |
| [Pillow](https://pillow.readthedocs.io/) | Image handling |
| [IPyKernel](https://ipython.readthedocs.io/) | Jupyter kernel support |
| [NBFormat](https://nbformat.readthedocs.io/) | Notebook format support |

## Installation and usage

Clone the repository and create a virtual environment using uv in PowerShell:

```powershell
git clone https://github.com/Emmagra/Powerlifting-Analysis.git
cd Powerlifting-Analysis
uv venv --python 3.14
.venv\Scripts\Activate.ps1
```

Install the required packages:

```powershell
uv pip install pandas numpy requests scipy matplotlib plotly reportlab pillow ipykernel nbformat
```

1. Download the OpenPowerlifting dataset.
2. Place the CSV or ZIP file in the project directory, or specify its location using the `POWERLIFT_DATA` environment variable.
3. Open the project in Visual Studio Code and select the virtual environment as the Jupyter kernel.
4. Run `Powerlifting_Analysis.ipynb`.
5. Run `Pdf_HTML_Report.ipynb`.
6. Open the generated HTML and PDF reports.

Internet access is required for API retrieval. Close the existing PDF before regenerating the reports.

## Learning resources and development

Course materials, the [Python documentation](https://docs.python.org/3/) and the package documentation linked above supported the development of this project.

Through iterative programming, testing and debugging, I developed my understanding of data types, reusable functions, API integration, statistical methods, visualization and automated reporting.

## Authorship and AI assistance

This individual examination project was developed by Emma Nilsen Granly.

[ChatGPT](https://chatgpt.com/) by OpenAI assisted with code generation, debugging, statistical explanations, visualization design and documentation.

The author is responsible for reviewing and understanding the implementation, analytical decisions and interpretation of results.

## Contributions

Feedback, corrections and suggestions are welcome through [GitHub Issues](https://github.com/Emmagra/Powerlifting-Analysis/issues).

To contribute, fork the repository, create a branch, test your changes and submit a pull request.

## Citation

If you use or adapt this project, please cite:

Granly, E. N. (2026). *Powerlifting: Global Participation and Strength Development* [Computer software]. GitHub. https://github.com/Emmagra/Powerlifting-Analysis

## License

The MIT License was selected to encourage open-source learning, transparency, reproducibility and reuse with minimal restrictions.

The license applies to the project code. External datasets and libraries retain their respective licensing conditions.

### MIT License

Copyright (c) 2026 Emma Nilsen Granly

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.