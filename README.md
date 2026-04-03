# Pokémon & Move Data Analysis

**Course:** IST652 – Scripting for Data Analysis  
**Author:** Omkar Godse  
**Semester:** Fall 2025

---

## Project Overview

This project explores the relationship between Pokémon attributes and the moves they can learn using two semi-structured JSON datasets retrieved from the [PokeAPI](https://pokeapi.co/). It demonstrates end-to-end proficiency in collecting, transforming, cleaning, and analyzing semi-structured data through Python and pandas, supported by visualizations and statistical summaries.

---

## Analytical Questions

| # | Question |
|---|----------|
| Q1 | Which Pokémon types have access to the highest average move power? |
| Q2 | Does a Pokémon's speed relate to the accuracy of moves it learns? |
| Q3 | Are physical or special moves stronger on average? |

---

## Project Structure

```
pokemon-move-analysis/
│
├── MiniProject_godse.ipynb          # Main Jupyter Notebook (full analysis)
│
├── data/
│   ├── raw/
│   │   ├── pokemon_raw.json         # Raw Pokémon data fetched from PokeAPI
│   │   └── moves_raw.json           # Raw move data fetched from PokeAPI
│   └── outputs/
│       ├── Q1_highest_power_moves_by_type.csv
│       ├── Q2_speed_vs_accuracy.csv
│       └── Q3_physical_vs_special_power.csv
│
├── plots/
│   ├── Q1_plot.png                  # Bar chart: Avg Move Power by Pokémon Type
│   ├── Q2_plot.png                  # Scatter plot: Speed vs Avg Move Accuracy
│   └── Q3_plot.png                  # Bar chart: Physical vs Special Move Power
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Data Sources

Both datasets are fetched live from the **PokeAPI** (`https://pokeapi.co/`):

- **Pokémon Dataset** – First 50 Pokémon with name, primary type, base stats (HP, Attack, Defense, Special Attack, Special Defense, Speed), and list of learnable moves.
- **Moves Dataset** – First 300 moves with name, type, power, accuracy, and damage class (physical / special / status).

Raw JSON files are saved locally under `data/raw/` for reproducibility.

---

## Workflow Summary

1. **Data Collection** – Fetch Pokémon and move data from PokeAPI using `requests`, with a rate-limit delay.
2. **DataFrame Construction** – Convert JSON to pandas DataFrames.
3. **Normalization** – Explode the Pokémon moves list into individual rows using `pd.explode()`.
4. **Merging** – Inner join on `move_name` to connect Pokémon stats with move attributes.
5. **Cleaning** – Handle missing `power` values (drop), impute missing `accuracy` values with median, coerce non-numeric values.
6. **Analysis** – Answer three analytical questions using grouped aggregations.
7. **Visualization** – Generate and save bar charts and scatter plots using `matplotlib`.
8. **Export** – Save results to CSV files under `data/outputs/`.

---

## Key Findings

- **Q1 – Type vs Move Power:** Fairy and Electric type Pokémon tend to have access to the highest average move power among the 50 Pokémon sampled.
- **Q2 – Speed vs Accuracy:** No meaningful correlation was found between a Pokémon's speed stat and the average accuracy of moves it can learn. Move accuracy is determined by move design, not Pokémon speed.
- **Q3 – Physical vs Special:** Special moves showed a slightly higher average power (~72.6) compared to physical moves (~71.1), consistent with the design of high-damage special attacks in the Pokémon game mechanics.

---

## Setup & Usage

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/pokemon-move-analysis.git
cd pokemon-move-analysis

# Install dependencies
pip install -r requirements.txt
```

### Running the Notebook

```bash
jupyter notebook MiniProject_godse.ipynb
```

> **Note:** Running the notebook from scratch will re-fetch data from PokeAPI (~350 API calls with a 0.15–0.2s delay). This takes approximately 1–2 minutes. If you want to skip fetching, the raw JSON files are already included in `data/raw/`.

---

## Limitations

- Move lists include all learning methods (TM, tutor, egg, level-up). Filtering by a specific method could provide deeper insights.
- Status moves (no power value) are excluded from power-based analyses.
- Accuracy imputation using median introduces minor estimation error.
- Only the first 50 Pokémon and 300 moves are analyzed; results may differ with full dataset coverage.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core scripting language |
| pandas | Data manipulation and analysis |
| requests | API data fetching |
| matplotlib | Data visualization |
| Jupyter Notebook | Interactive analysis environment |

---

## References

- [PokeAPI – The RESTful Pokémon API](https://pokeapi.co/)
