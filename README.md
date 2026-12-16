# 🎬 Movie Studio Strategy: Which Films Make Money?

![Python](https://img.shields.io/badge/Python-272D78?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQLite-272D78?style=flat-square&logo=sqlite&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-3386C7?style=flat-square&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-2EC4B6?style=flat-square)

**1,873 films released from 2010 to 2018. Drama is the most common genre but returns below average, while Mystery and Horror return over 200% on small budgets. Big-budget films were profitable 93% of the time, and July releases earned the highest median return.**

---

## 📌 Business Problem

A technology company is launching a new movie studio but has no film-making experience. Leadership needs to know **what kind of films to make** to earn a strong return on investment. This analysis looks past popularity and asks which films are actually profitable, by:

1. Genre
2. Production budget
3. Release month
4. Runtime and audience rating

---

## 📁 Data

| Source | Used for |
|:--|:--|
| The Numbers (`tn.movie_budgets.csv.gz`) | Production budgets and worldwide gross for 5,782 films |
| IMDB database (`im.db.zip`, SQLite) | Genres, runtime, average rating and vote counts |
| Box Office Mojo, TMDB, Rotten Tomatoes | Popularity, studio and gross data in the exploratory notebook |

Budgets were joined to IMDB on title and release year. The profitability analysis covers **1,873 films** released from 2010 to 2018 with a reported worldwide gross, of which 1,333 matched to IMDB genres.

**Key metric:** ROI = (worldwide gross minus production budget) / production budget. Medians are used because box office results are highly skewed.

---

## 🧠 Approach

1. **Data cleaning:** converted text money fields such as "$1,000,000" to numbers, parsed dates and removed films with no reported gross.
2. **SQL extraction:** queried the IMDB SQLite database for genres, runtimes and ratings, and deduplicated titles.
3. **Joining:** matched budgets to IMDB on title and year.
4. **Analysis:** median ROI, profit and share of profitable films by genre, budget tier, release month and runtime.

---

## 📊 Key Findings

### ROI by genre (genres with 40+ films)

| Genre | Films | Median ROI | Profitable | Median budget |
|:--|--:|--:|--:|--:|
| Mystery | 110 | **257%** | 79% | $13M |
| Horror | 145 | **204%** | 72% | $10M |
| Animation | 94 | 200% | **94%** | $88M |
| Sci-Fi | 120 | 187% | 82% | $95M |
| Adventure | 328 | 171% | 88% | $100M |
| Comedy | 472 | 149% | 81% | $28M |
| Action | 408 | 124% | 78% | $60M |
| Drama | 656 | **96%** | 70% | $19M |
| Crime | 215 | 72% | 67% | $30M |

All films: median ROI of 103%, with 68.8% profitable.

### ROI by budget

| Budget | Films | Median ROI | Profitable |
|:--|--:|--:|--:|
| Under $5M | 421 | 8% | 52% |
| $5M to $25M | 656 | 68% | 62% |
| $25M to $75M | 495 | 118% | 78% |
| Over $75M | 301 | **179%** | **93%** |

### Release timing and runtime

| Factor | Best | Worst |
|:--|:--|:--|
| Release month | **July** (171% median ROI), then November (135%) | April (49%) and October (55%) |
| Runtime | Over 130 minutes (194%) | 90 minutes or less (71%) |

Higher-rated films earn somewhat better returns (rank correlation of 0.30 between IMDB rating and ROI).

---

## 💡 Recommendations

1. **Make Animation, Adventure and Sci-Fi the tentpoles.** They need large budgets but deliver the biggest profits and are profitable 82% to 94% of the time.
2. **Run a low-budget Horror and Mystery slate** for high returns with little capital at risk.
3. **Do not lead with Drama.** It is the most produced genre but returns below average.
4. **Avoid micro-budgets.** Films under $5M lose money about half the time.
5. **Release in July or November** and avoid April and October.
6. **Aim for runtimes over 90 minutes and invest in quality,** which lifts returns.

---

## ⚠️ Limitations

- Only films with reported budgets and grosses are included, so very small releases are under-represented.
- Titles were matched on name and year, so a few films may be missed or mismatched.
- Gross excludes streaming, TV and merchandise revenue, and marketing spend is not in the budget.

---

## 📂 Repository Contents

| File | Description |
|:--|:--|
| [`business_case_analysis.ipynb`](business_case_analysis.ipynb) | Profitability analysis behind the findings above |
| [`student.ipynb`](student.ipynb) | Original exploratory analysis of all five data sources |
| [`project1.pdf`](project1.pdf) | Presentation |
| `zippedData/` | Raw data files |

---

## 🛠️ Tools

- **Python (Pandas, NumPy, Matplotlib, Seaborn)**
- **SQL (SQLite)** for the IMDB database
- **Jupyter Notebook**

---

<sub>Part of Patience Anono's analytics portfolio. See more at [padataanalytics.com](https://www.padataanalytics.com) and [github.com/PatienceAnono](https://github.com/PatienceAnono).</sub>
