# Maven Market – Retail Sales Performance Dashboard

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/Language-DAX-1F3A5F)
![Data Modeling](https://img.shields.io/badge/Skill-Star%20Schema-1B8A8F)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

An interactive **Power BI** dashboard that analyzes transactions, profit, revenue and returns for **Maven Market**, a multi-country grocery retailer. It gives managers one screen to see month-over-month performance, product brand results, store locations and progress against the revenue target.

![Topline Performance Dashboard](images/topline-performance.png)

> **Dashboard preview:** replace the image above with a screenshot of page 1 saved at `images/topline-performance.png`.
>
> **Live report:** [Add your Power BI "Publish to web" link here](#) *(optional – only if the data is safe to share publicly)*

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Problem and Objectives](#2-business-problem-and-objectives)
3. [Dataset](#3-dataset)
4. [Data Model](#4-data-model)
5. [DAX Measures](#5-dax-measures)
6. [Report Pages and Visuals](#6-report-pages-and-visuals)
7. [Interactivity and Navigation](#7-interactivity-and-navigation)
8. [Key Insights](#8-key-insights)
9. [Recommendations](#9-recommendations)
10. [Skills Demonstrated](#10-skills-demonstrated)
11. [Repository Structure](#11-repository-structure)
12. [How to Open the Project](#12-how-to-open-the-project)
13. [Future Improvements](#13-future-improvements)
14. [Author](#14-author)

---

## 1. Project Overview

| Item | Detail |
|---|---|
| **Project name** | Maven Market – Retail Sales Performance Dashboard |
| **Tool** | Microsoft Power BI Desktop |
| **Language** | DAX (measures), Power Query (data preparation) |
| **Report pages** | 2 – *Topline Performance* and *Notes* |
| **Canvas** | 1920 × 1080 (16:9), Fit to Page |
| **Theme** | Fluent 2 base theme |
| **Data tables** | 4 – `Transaction_Data`, `Products`, `Stores`, `Calendar` |
| **Measures** | 8 DAX measures |
| **Period covered** | Calendar year **1998** (report-level filter) |

---

## 2. Business Problem and Objectives

Retail leadership needs a single, fast view of how the business is performing: what is selling, where it sells, how profitable it is, and whether the company is on track against its revenue target.

### Questions the dashboard answers

- How do this month's **transactions, profit and returns** compare with last month?
- Which **product brands** generate the most transactions and profit, and what are their **profit margins** and **return rates**?
- Which **countries, states and cities** drive sales? Where are the best-performing stores?
- How is **weekly revenue** trending, and is revenue on track against the **target**?

### Project objectives

- Build a clean **star-schema** data model that supports consistent, fast measures.
- Create reusable **DAX measures** for revenue, profit, margin, return rate and prior-month comparison.
- Design an **interactive one-page executive dashboard** with geographic and product drill-down.
- Add a **Notes page** that communicates a business insight, with simple navigation.

---

## 3. Dataset

- **Source:** Maven Market sample retail dataset provided by [Maven Analytics](https://mavenanalytics.io/).
- **Content:** retail transactions, products, stores and dates for a multi-country grocery chain.
- **Period used in this report:** 1998 (set as a report-level filter on `Calendar[Year]`).

> The dataset belongs to Maven Analytics and is used here for learning and portfolio purposes.

**Data preparation (Power Query):** *[Add the steps you performed, for example: set correct data types, removed duplicates, merged returns data, created calculated columns, renamed fields.]*

---

## 4. Data Model

The model follows a **star schema**: one fact table surrounded by three dimension tables.

```
            ┌────────────┐
            │  Calendar  │
            └─────┬──────┘
                  │
┌──────────┐   ┌──┴───────────────┐   ┌──────────┐
│ Products ├───┤  Transaction_Data ├───┤  Stores  │
└──────────┘   └──────────────────┘   └──────────┘
                    (fact table)
```

| Table | Role | Fields used in the report |
|---|---|---|
| `Transaction_Data` | Fact table | Measures: Total Transactions, Total Revenue, Total Profit, Profit Margin, Return Rate, Revenue Target |
| `Products` | Dimension – *what* | `product_brand` |
| `Stores` | Dimension – *where* | `store_country`, `store_state`, `store_city` |
| `Calendar` | Dimension – *when* | `Year`, `Start of Month`, `Start Week Sunday`; measures: Last Month Transactions, Last Month Profit |

**Relationships:** *[Confirm in Model view – expected: one-to-many from each dimension to `Transaction_Data`, single direction, with `Calendar` marked as the date table.]*

**Why a star schema?** Simple relationships, faster queries, and filters that flow correctly from each dimension to the facts.

---

## 5. DAX Measures

| Measure | Table | Purpose |
|---|---|---|
| **Total Transactions** | `Transaction_Data` | Number of sales transactions |
| **Total Revenue** | `Transaction_Data` | Sales value for the selected period |
| **Total Profit** | `Transaction_Data` | Profit generated |
| **Profit Margin** | `Transaction_Data` | Profit as a share of revenue |
| **Return Rate** | `Transaction_Data` | Share of sold items that were returned |
| **Revenue Target** | `Transaction_Data` | Target used as the gauge maximum |
| **Last Month Transactions** | `Calendar` | Prior-month transactions (time intelligence) |
| **Last Month Profit** | `Calendar` | Prior-month profit (time intelligence) |

### DAX code

*Paste your own formulas below so readers can see your logic.*

```DAX
Total Transactions = -- paste your formula here

Total Revenue = -- paste your formula here

Total Profit = -- paste your formula here

Profit Margin = -- paste your formula here

Return Rate = -- paste your formula here

Revenue Target = -- paste your formula here

Last Month Transactions = -- paste your formula here

Last Month Profit = -- paste your formula here
```

---

## 6. Report Pages and Visuals

### Page 1 – Topline Performance

![Page layout](images/topline-performance.png)

| Visual | Type | Fields | Purpose |
|---|---|---|---|
| **Current Month Transactions** | KPI card | Total Transactions vs Last Month Transactions, trend by `Start of Month` | Shows whether sales volume is up or down vs last month |
| **Current Month Profit** | KPI card | Total Profit vs Last Month Profit, trend by `Start of Month` | Shows whether profit is up or down vs last month |
| **Current Month Returns** | KPI card | Returns measure vs last-month returns; status direction set to "Negative" (lower is better) | Tracks product returns |
| **Product brand matrix** | Matrix | `product_brand` × Total Transactions, Total Profit, Profit Margin, Return Rate; top 30 brands; sorted by transactions (descending) | Compares brand performance and highlights weak margins or high returns |
| **Store map** | Map | `store_city`, size = Total Transactions | Shows the geographic spread of sales |
| **Treemap** | Treemap | `store_country` > `store_state` > `store_city` by Total Transactions | Shows market size with drill-down |
| **Weekly Revenue Trending** | Clustered column | `Start Week Sunday` × Total Revenue | Shows the weekly revenue pattern |
| **Revenue vs. Target** | Gauge | Total Revenue against Revenue Target; filtered to the latest month | Shows progress to target |
| **Country slicer** | Slicer | `store_country` (USA selected by default) | Filters the page by country |
| **Logo** | Image | Maven Market logo | Branding |

<!-- TODO before publishing: the "Current Month Returns" card in the .pbix currently uses Total Transactions / Last Month Transactions. Replace with a returns measure so the card matches its title. -->

### Page 2 – Notes

A short insight page: **"Portland hits 1,000 sales in December."** It includes a back button and a **Back to Portland** button linked to a bookmark that returns to the map view.

![Notes page](images/notes.png)

---

## 7. Interactivity and Navigation

- **Report-level filter:** all pages are limited to `Calendar[Year] = 1998`.
- **Country slicer:** opens on USA and filters the whole page; select more countries or clear it to compare.
- **Drill-down:** the treemap drills from country to state to city.
- **Edited visual interaction:** the treemap does **not** filter the brand matrix, so the matrix keeps showing all brands while users explore locations.
- **Top N filters:** the gauge shows only the most recent month; the matrix shows the top 30 brands.
- **Bookmark and buttons:** the Notes page has a back button and a "Back to Portland" button linked to a bookmark.
- **Accessibility and readability:** large fonts (16–27 pt) and centered card titles on a fixed 1920 × 1080 canvas.

---

## 8. Key Insights

> Replace the examples below with real numbers from your dashboard. Specific figures make this section stand out.

| # | Insight | Evidence |
|---|---|---|
| 1 | **Portland reached 1,000 sales in December** | Notes page headline |
| 2 | *Top brand by profit:* **[brand name]** | *[profit amount, profit margin %]* |
| 3 | *Highest return rate:* **[brand name]** | *[return rate % vs average]* |
| 4 | *Strongest market:* **[country / state / city]** | *[transactions, share of total]* |
| 5 | *Weakest market:* **[country / state / city]** | *[transactions vs other markets]* |
| 6 | *Revenue vs target (latest month):* **[on / off track]** | *[revenue, target, % achieved]* |

---

## 9. Recommendations

*Examples – adjust to match your findings:*

1. **Promote high-margin brands** and give them more shelf space.
2. **Review suppliers or quality** for brands with above-average return rates.
3. **Run targeted campaigns** in the lowest-performing cities or states.
4. **Replicate what works** in top stores (such as Portland) across similar locations.
5. **Review the revenue target** if the gauge shows a consistent gap, up or down.

---

## 10. Skills Demonstrated

| Area | Evidence in this project |
|---|---|
| **Data modeling** | Star schema with one fact table and three dimension tables |
| **DAX** | Revenue, profit, margin, return rate, target and prior-month time-intelligence measures |
| **Data visualization** | KPI cards, matrix, map, treemap, gauge and column chart on a one-page executive layout |
| **Interactivity** | Slicers, drill-down, edited interactions, Top N filters, bookmarks and buttons |
| **Business storytelling** | A Notes page that turns a number into a message |
| **Documentation** | Clear README with model, measures and insights |

---

## 11. Repository Structure

```
maven-market-powerbi-dashboard/
│
├── Maven-Market-Dashboard.pbix      # Power BI report file
├── README.md                        # Project documentation
├── dax-measures.md                  # (optional) all DAX formulas
├── Maven-Market-Project-Details.pdf # (optional) full project write-up
│
└── images/
    ├── topline-performance.png      # Screenshot – page 1
    └── notes.png                    # Screenshot – page 2
```

---

## 12. How to Open the Project

1. Download or clone this repository:
   ```bash
   git clone https://github.com/<your-username>/maven-market-powerbi-dashboard.git
   ```
2. Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free, Windows).
3. Open `Maven-Market-Dashboard.pbix`.
4. If Power BI asks for data sources, point them to the Maven Market data files, or use **Refresh** if the data is embedded.

> **Note:** `.pbix` files are binary, so GitHub cannot preview them. Use the screenshots above for a quick look.

---

## 13. Future Improvements

- Add **year-over-year** comparison and a year slicer.
- Build a **product category** page (department, category, brand).
- Add a **customer** analysis page (segments, demographics).
- Add **row-level security** by region or country.
- Add **tooltips** with mini trend charts.
- Schedule a **data refresh** and publish to the Power BI Service.

---

## 14. Author

**[Samir Patil]**
Data Analyst | Power BI | DAX | SQL

- LinkedIn: [https://www.linkedin.com/in/samirnpatil0/](#)
- GitHub: [https://github.com/dashboard](#)
- Email: patilsamir531@gmail.com

---

*Dataset: Maven Market by [Maven Analytics](https://mavenanalytics.io/). Used for educational and portfolio purposes.*
