# what-makes-me-tired
Analysis of my daily habits and tiredness

Pet project for the Massive Data Mining course (UPF). For 49 days (October 5 – November 22, 2026) I recorded my daily habits and rated how tired I felt from 1 (not tired) to 5 (very tired).

My hypotheses were that I get more tired when I sleep less, study more, spend more time on screens and go to the gym more.

## Dataset
`data/Why_Am_I_So_Tired_final.xlsx` (sheet `Daily data`), one row per day, collected by me. It includes study hours, sleep hours, screen time, gym minutes and other habits, my tiredness, and short notes about special days (party, sick).

## Analysis
The notebook `tiredness_analysis.ipynb`:
1. Loads and cleans the data.
2. Shows how my tiredness changed over time.
3. Calculates the correlation between each habit and my tiredness to check the hypotheses.
4. Compares party and sick days with normal days.

Figures are saved in `figures/`, the correlation table in `results/`, and the report is in `report/report.pdf`.

## How to run
Open `tiredness_analysis.ipynb` in Google Colab or Jupyter, make sure the Excel file is available (in `data/` or in the same folder), and run all cells. Python packages: see `requirements.txt`.

## Main results
- Sleeping less and more screen time were related to more tiredness, but only weakly.
- Studying more was related to *less* tiredness, partly because on party days I barely studied but was tired.
- Gym time had no relationship with tiredness.
- Party and sick days had a bigger effect than my daily habits.

## Generative AI
ChatGPT and Claude were used as support tools (details in the report).

