# Housing Affordability in England and Wales (1997–2025)

Individual data visualisation project, Goldsmiths, University of London.

**Research questions**
1. How has housing affordability changed in England and Wales between 1997 and 2025, and has the improvement since 2021 reached all regions equally?
2. Are recent changes in affordability driven mainly by house prices or by earnings?
3. How different is affordability across local areas, and how does London compare with the rest of England and Wales?

## Files
| Path | Contents |
|---|---|
| `housing_affordability.ipynb` | Full analysis: loading, cleaning, descriptive statistics and all figures |
| `data/housing_affordability_2025.xlsx` | Raw data, unedited: ONS *House price to workplace-based earnings ratio*, 2025 edition (released 26 March 2026) |
| `data/la_clean.csv`, `data/region_clean.csv` | Cleaned long-format data produced by the notebook |
| `figures/` | All report figures (300 DPI PNG), produced by the notebook |

## Data source and licence
Office for National Statistics (2026) *House price to workplace-based earnings ratio*.
https://www.ons.gov.uk/peoplepopulationandcommunity/housing/datasets/ratioofhousepricetoworkplacebasedearningslowerquartileandmedian
Contains public sector information licensed under the Open Government Licence v3.0.

## How to run
Open the notebook in Jupyter or Google Colab from the repository folder and choose **Run all**. Requires Python 3 with pandas, numpy, matplotlib and openpyxl (`pip install -r requirements.txt`).
