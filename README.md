# 🌴 Sri Lanka Tourism Dashboard: Where Do Visitors Come From, and When?

![Power BI](https://img.shields.io/badge/Power%20BI-Tourism%20Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Time%20Intelligence-0B5A66)
![Power Query](https://img.shields.io/badge/Power%20Query-Cleaning%20%26%20Modelling-217346)
![Dataset](https://img.shields.io/badge/Data-Sri%20Lanka%20Tourist%20Arrivals%202018--2026%20(Kaggle)-20BEFF)

A **Power BI** project that answers one business question: **which countries send the most visitors to Sri Lanka, and in which months do they arrive?** The dashboard covers **13.4 million arrivals** from **202 countries** across **106 months** (January 2018 to October 2026) on a single page.

![Dashboard](powerbi/SriLanka_Tourism_Dashboard.png)

---

## 🎯 Business Question

Sri Lanka's tourism sector needs to know where its visitors come from and when they come, so it can plan marketing, flights and accommodation. This project finds:

- 🌍 Which countries and regions send the most visitors
- 📅 Which months are the peak and the quiet season
- 🔀 Whether the biggest markets arrive all year or only in one season
- 📉 How arrivals fell during COVID and how far they have recovered
- 🇮🇳 How dependent Sri Lanka is on its top market

---

## 🔑 Key Findings

All figures use **13,435,266 arrivals** from January 2018 to October 2026.

| # | Finding | Evidence |
|---|---|---|
| 1 | **India is the number one market** | **2,799,472** arrivals, **20.8%** of the total, ahead of the UK (9.7%), Russia (7.3%), China (6.9%) and Germany (6.6%) |
| 2 | **Five markets bring half of all visitors** | India, UK, Russia, China and Germany together make up **51%** of arrivals |
| 3 | **Western Europe is the top region** | **33.0%** (4.43M), ahead of South Asia **25.8%** (3.47M), Eastern Europe 13.2% and East Asia 9.2% |
| 4 | **December to March is the peak season** | These four months bring **46.2%** of yearly arrivals (Dec 12.1%, Feb 11.8%, Jan 11.7%, Mar 10.6%). May is the quietest month at 4.6% |
| 5 | **India comes all year, Russia and the UK come in winter** | India's busiest month is only 1.5x its quietest. Russia peaks at 9.7x its low (175.8K in January against 18.0K in June) and the UK at 3.6x |
| 6 | **COVID cut arrivals by about three quarters** | 1,913,702 in 2019 fell to 507,704 in 2020 (**-73.5%**) and bottomed at 194,494 in 2021 |
| 7 | **Arrivals are fully recovered** | 2,362,521 in 2025 is **+23.5%** above 2019 and +1.2% above the 2018 level |
| 8 | **India's share keeps growing** | **18.2%** in 2018 to **26.8%** in 2026 so far (it spiked to 28.9% in 2021 only because other markets disappeared) |
| 9 | **Growth has flattened in 2026** | January to October 2026 is 1,862,304, which is **-1.5%** against the same months of 2025 (1,890,687) |
| 10 | **Many country-months are zero** | 5,490 of 20,230 rows (27.1%) record zero arrivals, so many country-months are empty |

**Recommendation:** keep India as the anchor market but reduce the dependence on it, and target Europe and Russia with winter packages. Use the May to September gap to attract visitors from markets that already travel in those months. Treat the 2026 dip as a signal to watch, not a conclusion, because ten months of data is not a full year.

> ⚠️ These are **patterns in arrival counts**, not explanations. The data does not say why visitors choose a month or whether they would come back.

---

## 🧰 Tools and Workflow

| Stage | Tool | What was done |
|---|---|---|
| 1️⃣ Clean | **Power Query** | Typed the columns, removed two aggregate rows, checked totals against official figures |
| 2️⃣ Model | **Power BI + DAX** | Date table, region mapping table, five measures, a year label that marks 2026 as year to date |
| 3️⃣ Visualise | **Power BI Desktop** | One-page dashboard with a custom canvas background (see Stage 2) |

---

## 📦 Dataset

- **Source:** *Sri Lanka Tourist Arrivals Dataset (2018 - 2026)* by Ishan Hansaka Silva on [Kaggle](https://www.kaggle.com/search?q=Sri+Lanka+Tourist+Arrivals+Dataset) (licence: see the dataset page on Kaggle)
- **File used:** `sl_tourist_arrivals_dataset.csv`
- **Raw size:** 20,254 rows, 204 countries, 106 months
- **Final size:** 20,230 rows, 202 countries

The raw file is not stored in this repository. Download it from Kaggle and place it in `data/`.

| Column | Meaning |
|---|---|
| `Date` | First day of the month (for example `2018-01-01`) |
| `Country` | Country of origin |
| `Arrivals` | Number of tourist arrivals from that country in that month |

Added by this project:

- `country_region_mapping.csv` in [`data/`](data/): maps every country to a **Region** (11 regions) and a **Continent**
- A **Date table** with `Year`, `Month No`, `Month` and `Year Label`

---

## 🧹 Data Cleaning

| Step | Action | Result |
|---|---|---|
| 1 | Loaded the CSV and set `Date` to Date and `Arrivals` to Whole Number | Correct types |
| 2 | Checked for blanks and nulls | **0** missing values |
| 3 | Removed `European Union` and `Antarctica`, which are not countries | 24 rows removed, 20,254 → **20,230** |
| 4 | Built the region mapping (11 regions) and related it to `Country` | Every country has a region, none unmatched |
| 5 | Built a Date table that ends at the last month in the data | Year to date comparisons stay fair |
| 6 | Sorted `Month` by `Month No` | Jan to Dec order instead of alphabetical |
| 7 | Added `Year Label` so the last year shows as **2026 (YTD)** | Incomplete year is clearly marked |
| 8 | Checked totals against official figures | 2018 (**2,333,796**) and 2025 (**2,362,521**) match the Sri Lanka Tourism Development Authority annual totals, and so do January 2026 (277,327) and February 2026 (279,328) |

Decisions and checks:

- **Only two rows were removed, and they hold almost no data.** European Union and Antarctica carry 1 arrival each, so the total moved from 13,435,268 to 13,435,266. They are removed because a region or a continent in a country column would break the country charts.
- **2026 is not complete.** The data stops at October 2026. Years 2018 to 2025 are compared as full years, and 2026 is labelled YTD.
- **Seasonality uses full years only (2018 to 2025)**, so the missing November and December of 2026 cannot distort the monthly shares.
- **Zero rows are kept.** A zero means no recorded arrivals from that country in that month, which is real information for the heatmap.

---

## 📉 Stage 1: Data Model

Files: [`data/country_region_mapping.csv`](data/country_region_mapping.csv)

```
country_region_mapping (1) ──► (*) Tourism (*) ◄── (1) Date
        Country                    Country   Date          Date
```

- `Tourism` is the fact table (Date, Country, Arrivals).
- `Date` is a marked date table that ends at the last data month.
- `country_region_mapping` is a lookup table that adds Region and Continent.

---

## 📊 Stage 2: Power BI Dashboard

Files: [`powerbi/SriLanka_Tourism_Dashboard.pbix`](powerbi/SriLanka_Tourism_Dashboard.pbix), [`powerbi/SriLanka_Tourism_Dashboard.pdf`](powerbi/SriLanka_Tourism_Dashboard.pdf), [`powerbi/SriLanka_Tourism_Dashboard.png`](powerbi/SriLanka_Tourism_Dashboard.png) and the canvas [`powerbi/SriLanka_Tourism_Background.png`](powerbi/SriLanka_Tourism_Background.png)

A one-page 16:9 dashboard built on 20,230 rows with a custom Sri Lankan themed canvas (Sigiriya, palm trees and a teal, gold and maroon palette).

- **4 KPI cards:** Total Arrivals, YoY Growth, Top Source Country and Peak Month
- **Where from (3 visuals):** filled map of arrivals by country, top 10 source countries and share by region
- **When (3 visuals):** monthly arrivals trend by year, seasonality by month (peak months highlighted) and a heatmap of the top 8 countries by month
- **3 slicers:** Year, Region and Country
- **Key Insights panel** with six fixed findings from this analysis
- The latest year is labelled **2026 (YTD)** in every chart that shows years.
- The seasonality chart uses full years 2018 to 2025 only.

### 🧮 DAX measures

```dax
Total Arrivals = SUM ( Tourism[Arrivals] )

Arrivals LY =
CALCULATE ( [Total Arrivals], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
```

```dax
YoY % =
VAR LastDate  = CALCULATE ( MAX ( Tourism[Date] ), ALL ( Tourism ) )
VAR LastYear  = YEAR ( LastDate )
VAR LastMonth = MONTH ( LastDate )
VAR YearPicked = ISCROSSFILTERED ( 'Date'[Year] )
VAR Cur  = CALCULATE ( [Total Arrivals], REMOVEFILTERS ( 'Date' ), 'Date'[Year] = LastYear )
VAR Prev = CALCULATE ( [Total Arrivals], REMOVEFILTERS ( 'Date' ),
                       'Date'[Year] = LastYear - 1, 'Date'[Month No] <= LastMonth )
RETURN
IF (
    YearPicked,
    DIVIDE ( [Total Arrivals] - [Arrivals LY], [Arrivals LY] ),
    DIVIDE ( Cur - Prev, Prev )
)
```

With no year selected, the card compares the latest year (January to October 2026) with the same months of 2025, which gives **-1.5%**. With a year selected, it compares that year with the year before.

```dax
Peak Month =
VAR LastYear = YEAR ( CALCULATE ( MAX ( Tourism[Date] ), ALL ( Tourism ) ) )
VAR FullYearsOnly = NOT ISCROSSFILTERED ( 'Date'[Year] )
VAR T =
    ADDCOLUMNS (
        VALUES ( 'Date'[Month No] ),
        "@A", IF ( FullYearsOnly,
                   CALCULATE ( [Total Arrivals], 'Date'[Year] < LastYear ),
                   [Total Arrivals] )
    )
VAR M = MAXX ( TOPN ( 1, T, [@A], DESC ), 'Date'[Month No] )
RETURN FORMAT ( DATE ( 2000, M, 1 ), "MMMM" )
```

Without this rule the card would show February, because the partial 2026 adds ten months but not November or December. Using full years, the peak month is **December**, which matches the seasonality chart.

```dax
Top Source Country =
MAXX ( TOPN ( 1, VALUES ( Tourism[Country] ), [Total Arrivals], DESC ), Tourism[Country] )
```

Date table and year label:

```dax
Date =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2018, 1, 1 ), EOMONTH ( MAX ( Tourism[Date] ), 0 ) ),
    "Year", YEAR ( [Date] ),
    "Month No", MONTH ( [Date] ),
    "Month", FORMAT ( [Date], "MMM" )
)

Year Label =
IF (
    'Date'[Year] = YEAR ( MAX ( 'Date'[Date] ) ) && MONTH ( MAX ( 'Date'[Date] ) ) < 12,
    'Date'[Year] & " (YTD)",
    FORMAT ( 'Date'[Year], "0" )
)
```

---

## 🗂️ Repository Structure

```
powerbi-sri-lanka-tourism-dashboard/
├── README.md
├── data/                  (raw CSV is not stored, see Dataset)
│   └── country_region_mapping.csv
└── powerbi/
    ├── SriLanka_Tourism_Dashboard.pbix
    ├── SriLanka_Tourism_Dashboard.pdf
    ├── SriLanka_Tourism_Dashboard.png
    └── SriLanka_Tourism_Background.png
```

## ▶️ How to Reproduce

1. Download `sl_tourist_arrivals_dataset.csv` from the Kaggle dataset page and put it in `data/`.
2. **Power Query:** load the CSV, set the column types and remove `European Union` and `Antarctica` from `Country`.
3. **Model:** load `data/country_region_mapping.csv`, create the Date table, relate `Date[Date]` to `Tourism[Date]` and `country_region_mapping[Country]` to `Tourism[Country]`, sort `Month` by `Month No`, and mark the Date table.
4. **Measures:** add the DAX measures and the `Year Label` column from Stage 2.
5. **Report:** open the `.pbix`, or build the visuals and set `powerbi/SriLanka_Tourism_Background.png` as the canvas background (16:9, Fit, 0% transparency).

---

## ⚠️ Limitations

- **Patterns, not causes.** The data shows when and from where visitors arrive, not why.
- **2026 is year to date.** It covers January to October only, so it cannot be compared with full years. The 2026 growth figure uses the same ten months of 2025.
- **Regions are my own grouping**, not the official regions of the Sri Lanka Tourism Development Authority. For example Turkey is placed in the Middle East and Russia in Eastern Europe, so regional shares can differ from official reports.
- **Origin is the country listed in the dataset.** Official statistics count arrivals by country of residence, which can differ from nationality.
- **No spending, purpose of visit or length of stay.** The data counts visitors, not tourism income.
- **COVID years are included.** The 2020 and 2021 collapse lowers the totals and weakens the seasonal pattern in any all-years view, which is why seasonality uses 2018 to 2025 shares and the heatmap is best read together with the trend chart.
- **Zero rows are common (27.1%).** Many countries record no arrivals in some months, so their monthly patterns can be noisy.
- **One Kaggle snapshot** from a community upload. I checked it against the official 2018 and 2025 totals and two months of 2026, but not every month.
- **Fixed insights.** The Key Insights panel is text on the canvas, so it describes the full dataset and does not change with the slicers.

---

## 👩‍💻 Author

**Imanathul Reyyan**
BSc Applied Data Analytics, University of Colombo

🔗 [LinkedIn](https://www.linkedin.com/in/imanathul-reyyan) · 🌐 [Portfolio](https://imanathulreyyan.github.io)

*Part of my data analytics portfolio.*
