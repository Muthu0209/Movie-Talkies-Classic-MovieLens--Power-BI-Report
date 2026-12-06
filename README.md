# 🎬 Movie Talkies: Classic – MovieLens Power BI Report
Interactive 3-page Power BI report on classic MovieLens movies (up to 2000): what was released, who watches, and what gets rated highest. Built with Power Query, DAX, bookmarks and slicers.

Built as the capstone project for the PL-300: Microsoft Power BI Data Analyst course (Great Learning).

> **Role:** Data Analyst · **Tool:** Power BI Desktop (DAX, Power Query) · **Deliverable:** `Movie Lens Project.pbix`

---

## 📌 Business Context

MovieLens is preparing its *Movie Talkies: Classic* edition to engage viewers with strong movie preferences and attract new customers to classic films. This report answers eight business questions about the movies, the community and the ratings.

## Questions Answered

| # | Question | Visual(s) |
|---|----------|-----------|
| Q1 | How many movies were released till 2000? How many distinct genres? | 2 cards |
| Q2 | How big is the community and what is the gender split? | Card + donut |
| Q3 | Genre preferences by gender | Area chart (by Genre Group) |
| Q4 | Average rating overall; movie distribution across genres | Gauge + stacked bar |
| Q5 | Demographics by age group and gender; where users live | Clustered column + map |
| Q6 | Age group × profession engagement | Matrix with colour scale |
| Q7 | Top-rated movies and genres | 2 treemaps toggled by bookmarks + buttons |
| Q8 | Link between user age and ratings; rating trend by year | Scatter + column chart with average line |

## 📄 Report Pages

1. **Movies & Ratings Overview** – Q1–Q4, Decade slicer, page navigation
2. **User Demographics** – Q5–Q6, Decade and Occupation slicers, page navigation
3. **Top Rated & Age Insights** – Q7–Q8, Decade / Occupation / Age group / Genre slicers, bookmark buttons, page navigation

## 🗂️ Data

| File | Rows | Description |
|------|------|-------------|
| `movies.csv` | 3,883 | `movie_id`, `movie_name`, `year`, `genres` (pipe-separated) |
| `users.csv` | 6,040 | `user_id`, `gender`, `age`, `zipcode`, `occupation` |
| `ratings.csv` | 1,000,209 | `user_id`, `movie_id`, `rating` (1–5) |

Source: MovieLens (GroupLens Research), supplied through the course.

## 🧱 Data Model

Star schema with `ratings` as the fact table:

```
movies (1) ───< ratings >─── (1) users
```

- Both relationships are one-to-many, single direction, active
- No circular paths

## 🧹 Cleaning & Transformation

- Imported `movies.csv` with **File Origin 1252 (Western European)** so accented titles display correctly
- Promoted first row to headers; set correct data types on every column
- Kept `zipcode` as **Text** (preserves leading zeros) and tagged it as *Postal Code* for the map
- Renamed the ratings query to `ratings` for clean DAX references
- Checked column quality: 0% errors, 0% empty, no duplicate keys

## 🧮 Calculated Columns & Measures (DAX)

```DAX
-- movies
Primary Genre = LEFT ( movies[genres], FIND ( "|", movies[genres] & "|" ) - 1 )
Genre Group   = movies[Primary Genre] & " based"
Decade =
    VAR d = IF ( movies[year] < 1920, 1920, INT ( movies[year] / 10 ) * 10 )
    RETURN d & "s"

-- users: age buckets; under-18 placeholder (age = 1) assigned by occupation
age_group =
    VAR a = users[age]
    VAR occ = users[occupation]
    RETURN
        IF ( a < 18,
            SWITCH ( TRUE (),
                occ = "retired", "55+",
                occ IN { "academic/educator", "executive/managerial", "lawyer", "farmer" }, "35-44",
                occ IN { "technician/engineer", "sales/marketing", "artist", "programmer", "other or not specified" }, "25-34",
                occ IN { "K-12 student", "college/grad student", "unemployed" }, "18-24",
                "25-34" ),
            SWITCH ( TRUE (),
                a < 25, "18-24", a < 35, "25-34", a < 45, "35-44", a < 55, "45-54", "55+" ) )

-- measures
Total Movies      = COUNTROWS ( movies )
Distinct Genres   = DISTINCTCOUNT ( movies[Primary Genre] )
Total Users       = COUNTROWS ( users )
Active Users      = DISTINCTCOUNT ( ratings[user_id] )
Avg Rating        = AVERAGE ( ratings[rating] )
Rating Count      = COUNTROWS ( ratings )
Avg Rating (100+) = IF ( [Rating Count] >= 100, [Avg Rating] )
```

## 💡 Design Decisions Worth Noting

- **Top-rated movies need a minimum-ratings threshold.** A plain Top 10 by average rating surfaces obscure titles with one or two 5-star votes. `Avg Rating (100+)` returns blank below 100 ratings, so Top N ranks only well-rated, widely-seen movies.
- **`Active Users` vs `Total Users`.** `Total Users` counts the users table and ignores the Decade slicer; `Active Users` counts users who rated movies, so it responds to Decade and Occupation slicers.
- **Edit interactions** keep slicers from filtering visuals they should not (e.g. Genre slicer affects only Q8; user slicers don't alter the movie-only visuals).
- **Bookmarks (Data unticked)** toggle between the two treemaps without resetting slicer selections.

## ✅ Validation Checks

| Check | Expected |
|-------|----------|
| Total movies | 3,883 |
| Distinct primary genres | 18 |
| Users | 6,040 |
| Overall average rating | ~3.58 |
| Movies in the 1990s | 2,283 |

## 🚀 How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows)
2. Open `Movie Lens Project.pbix`
3. In Power BI Desktop, hold **Ctrl** and click buttons / navigators to follow them (or use Reading view)

If you want to refresh from source, update the file paths under **Transform data → Data source settings** to point at your local copies of the CSVs.

## 🛠️ Skills Demonstrated

Power Query cleaning · Data modelling (star schema) · DAX measures and calculated columns · Bookmarks, buttons and page navigation · Edit interactions · Conditional formatting · Dashboard design and storytelling

## 📁 Repository Structure

```
├── Movie Lens Project.pbix
├── README.md
├── docs/
│   └── screenshots/        # 4 dashboard images (see Dashboard Preview)
└── data/                   # optional – see note below
```

## 🖼️ Dashboard Preview

### Page 1 – Movies & Ratings Overview (Q1–Q4)
![Page 1 – Movies & Ratings Overview](docs/screenshots/page-1-movies-ratings-overview.png)

### Page 2 – User Demographics (Q5–Q6)
![Page 2 – User Demographics](docs/screenshots/page-2-user-demographics.png)

### Page 3 – Top Rated & Age Insights (Q7–Q8)
Top Rated Movies view:
![Page 3 – Top Rated Movies](docs/screenshots/page-3-top-rated-movies.png)

Top Rated Genres view (toggled with bookmark buttons):
![Page 3 – Top Rated Genres](docs/screenshots/page-3-top-rated-genres.png)

## 👤 Author

**Muthulakshmi Viswanathan** – Data Analyst, Toronto, Canada
