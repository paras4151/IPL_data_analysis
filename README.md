# IPL 2022 - Exploratory Data Analysis 🏏

A simple EDA project on the IPL 2022 season data, done using Pandas, Matplotlib and Seaborn. This was mainly a practice project for me to get comfortable with `groupby`, `value_counts`, and basic Seaborn plots while answering some fun cricket questions along the way.

## 📌 About the project

I took the IPL 2022 match data (74 matches) and tried to answer a bunch of questions I was curious about - like which team won the most matches, does winning the toss actually help you win the match, who scored the most runs, who had the best bowling figures, etc.

Nothing fancy here, just clean, beginner-friendly EDA - load data → clean it a bit → ask questions → answer with pandas/seaborn → plot it.

## 📂 Dataset

- File: `IPL.csv`
- 74 rows (matches) x 20 columns
- Columns include: `match_id`, `date`, `venue`, `team1`, `team2`, `stage`, `toss_winner`, `toss_decision`, `first_ings_score`, `second_ings_score`, `match_winner`, `won_by`, `margin`, `player_of_the_match`, `top_scorer`, `highscore`, `best_bowling`, `best_bowling_figure`

## ❓ Questions answered in this notebook

- Are there any null values in the data?
- Which team won the most matches?
- What's the toss decision trend (bat vs field)?
- Does winning the toss increase your chance of winning the match?
- How do teams usually win - by runs or by wickets?
- Who won the most "Player of the Match" awards?
- Who are the top run scorers of the season?
- Who are the top wicket takers / best bowling figures?
- Which venue hosted the most matches?
- Who won by the biggest run margin?
- Who scored the highest individual score?
- Who had the best bowling figures of the season?

## 🛠️ Tools/Libraries used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 🚀 How to run this

1. Clone this repo
   ```bash
   git clone <repo-link>
   cd ipl-2022-eda
   ```
2. Install the requirements
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Open the notebook
   ```bash
   jupyter notebook ipl_project.ipynb
   ```
4. Run all cells

## 📊 Some quick insights

- Most matches in the season went down to a chase (won by wickets more often than runs).
- Winning the toss gives a decent edge, but it's not a guarantee of winning the match.
- Wankhede Stadium and Brabourne Stadium hosted a good chunk of the matches since most games were played in Mumbai/Pune this season.
- Quinton de Kock had the highest individual score of the season.

## 📝 Notes

This is a learning project, so the code isn't optimized for production - just trying to get the analysis right and the plots readable. Will keep improving it as I learn more (maybe add a Streamlit dashboard later).

## 🙋‍♂️ Author

Paras Yadav
