# Powerlifting: Global Participation and Strength Development

**Author:** Emma Nilsen Granly  
**Course:** HEL-8048 – Programming, UiT The Arctic University of Norway  
**Semester:** Autumn 2026 | **Language:** Python | **License:** MIT

## Purpose and research questions

My interest in powerlifting motivated this exploratory project, which demonstrates data processing, API integration, reusable functions, statistical analysis and automated visualization and reporting.

1. How does recorded powerlifting participation vary geographically after accounting for population size?
2. How has participation developed over time across equipment categories, federations and sexes?
3. How does strength performance vary by sex, bodyweight, weight class and competition year within IPF Classic powerlifting?

## Data sources

- [OpenPowerlifting](https://openpowerlifting.gitlab.io/opl-csv/bulk-csv.html): public competition records, snapshot 7 November 2026. The incomplete 2026 season is excluded.
- [World Bank API](https://datahelpdesk.worldbank.org/knowledgebase/topics/125589-developer-information): population estimates ([SP.POP.TOTL](https://data.worldbank.org/indicator/SP.POP.TOTL)).
- [International Powerlifting Federation](https://www.powerlifting.sport/): rules, weight classes and historical context.

## Project files and outputs

- `Powerlifting_Analysis.ipynb`: data preparation, statistics and seven visualization sections.
- `Powerlifting_Reports.ipynb`: generates the HTML and PDF from saved results.
- `Powerlifting_Interactive_Explorer.html`: figures, numerical findings, country search and athlete name search.
- `Powerlifting_Project_Report.pdf`: methodological justification, design choices and limitations.
- `requirements.txt`, `LICENSE`, `CITATION.cff` and `.gitignore`: dependencies, licensing, citation and repository configuration.

The original dataset, virtual environment and intermediate results (`.powerlifting_results/`) are excluded from version control. Generated reports appear beside the notebooks.

## Built with

Python 3.14 and the following packages, listed in `requirements.txt`:

| Packages | Purpose |
|---|---|
| [Pandas](https://pandas.pydata.org/docs/) and [NumPy](https://numpy.org/doc/) | Data processing and numerical calculations |
| [Requests](https://requests.readthedocs.io/) | API retrieval |
| [SciPy](https://docs.scipy.org/doc/scipy/) | Statistics |
| [Matplotlib](https://matplotlib.org/stable/) and [Plotly](https://plotly.com/python/) | Static and interactive visualizations |
| [ReportLab](https://docs.reportlab.com/) and [Pillow](https://pillow.readthedocs.io/) | PDF and image handling |
| IPyKernel and NBFormat | Notebook support |

## Installation and usage

With uv installed, run in PowerShell:

```powershell
git clone https://github.com/Emmagra/Powerlifting-Analysis.git
cd Powerlifting-Analysis
uv venv --python 3.14
.venv\Scripts\Activate.ps1
uv pip install -r requirements.txt
```

1. Download the OpenPowerlifting dataset linked above. Place the main CSV or ZIP containing one CSV in the project directory, or set `POWERLIFT_DATA` to its path before starting the kernel.
2. Select the virtual environment as the Jupyter kernel in VS Code.
3. Run `Powerlifting_Analysis.ipynb`, then `Powerlifting_Reports.ipynb`.
4. Open the generated HTML and PDF.

Internet access is required for the API. Close the PDF before regenerating reports. Reporting-only changes can reuse saved results.

## Learning resources and authorship

Course materials, [Python documentation](https://docs.python.org/3/) and the package documentation above supported my work with functions, data types, APIs, visualization and reporting. Iterative testing and debugging helped refine the implementation and interpretation.

Emma Nilsen Granly developed this individual examination project. [ChatGPT](https://chatgpt.com/) assisted with code generation, debugging, statistical explanations, visualization and documentation. The author is responsible for reviewing and understanding the code and interpreting the results.

## Contributions, citation and license

Suggestions are welcome through GitHub Issues. To contribute, fork the repository, create a branch, test changes and submit a pull request.

See [CITATION.cff](CITATION.cff) for citation information. The code is released under the [MIT License](LICENSE); external data and libraries retain their respective licensing conditions.