# British Airways Customer Feedback Analysis - Tableau

An interactive Tableau dashboard that turns British Airways customer reviews into a clear view of satisfaction by service area, country, aircraft and month.

> **Dataset:** customer reviews of British Airways (`ba_reviews.csv`). Each review has an overall rating and six service ratings (seat comfort, cabin staff service, food and beverages, ground service, value for money and entertainment), plus traveller type, seat type, aircraft, route, review date and flight date. Reviews are joined to a country reference table (`Countries.csv`) for country, continent and region.

---

## 📊 Dashboard Preview

![British Airways Review Dashboard](images/dashboard-preview.png)

The dashboard is a single page, **Review Dashboard**. A metric selector and five filters let stakeholders explore customer feedback without touching the data.

| Component | Type | What it shows |
|---|---|---|
| **Summary** | Text table | Average overall rating and the six service ratings, side by side |
| **Map** | Filled map | Average of the selected metric for each country, with the number of reviews in the tooltip |
| **Line Chart** | Line chart | Average of the selected metric by month. Clicking a month filters the rest of the dashboard |
| **Aircraft** | Bar chart | Average of the selected metric and the number of reviews for each aircraft |
| **Pick a Metric** | Parameter control | Switches the Map, Line Chart and Aircraft chart between 7 metrics: Overall Rating, Cabin Staff Service, Entertainment, Food Beverages, Ground Service, Seat Comfort and Value For Money |
| **Date / Continent / Traveller Type / Seat Type / Aircraft** | Filters | Narrow the views to a period, region, customer type, cabin or aircraft |

---

## 💼 Business Value

Customer reviews are rich, but hard to use at scale. A single overall score hides which part of the experience is helping or hurting, and review data is often scattered across spreadsheets and read one comment at a time. This dashboard organises it, so a team can see which service areas, markets, aircraft and time periods are driving satisfaction.

**What the dashboard delivers**

- **One view of the customer experience.** Overall rating and six service dimensions sit together, so weak spots stand out.
- **Self-service exploration.** Teams can switch metric, filter by customer type or cabin, and click a month to focus the whole page, without requesting a new report.
- **Context for every score.** Review counts appear alongside averages, so a high or low score based on very few reviews is easy to spot.
- **A cleaner fleet view.** The aircraft field was inconsistent in the source (mixed entries and variant spellings), so 140 irregular values are grouped as "Various" to keep the chart readable.
- **Simple inputs.** The dashboard runs on two CSV files, with no database or special setup.

**Decisions it can support**

| Business question | Dashboard view | Example decision |
|---|---|---|
| Which part of the experience is weakest? | Summary + Pick a Metric | Prioritise investment where ratings lag |
| Is satisfaction improving or slipping? | Line Chart | Check whether a change had an effect, and catch dips early |
| Which markets are happiest or most dissatisfied? | Map + Continent filter | Target recovery and communication by market |
| Do aircraft, cabins or traveller types differ? | Aircraft chart + Seat Type and Traveller Type filters | Direct fleet and cabin spending, and tailor service to customer type |
| Can I trust this score? | Review counts in the Aircraft chart and Map tooltip | Avoid acting on averages built from very few reviews |

### Reusable Design

Nothing in the structure is specific to airlines. Any business that collects ratings across several parts of the customer experience can reuse it by swapping the fields:

| In this project | Could become |
|---|---|
| Airline review ratings | Hotel, restaurant, bank, retail or software survey scores |
| Cabin staff, food, seat comfort, ground service | Touchpoint ratings such as staff, product, delivery, support and value |
| Aircraft and seat type | Product line, store, room type or service tier |
| Traveller type | Customer segment |
| Country map | Branch, store or regional map |

---

## 🧱 Data Model & Workflow

1. **Connect** the two CSV files in Tableau and relate them: the review's `place` field matches `Country` in the reference table, which adds continent and region.
2. **Clean the fleet field** by grouping 140 irregular aircraft values into a single "Various" group, creating `Aircraft (grouped)`.
3. **Build a metric switcher**: a "Pick a Metric" parameter and a `Metric Selected` calculated field let one set of charts show any of the 7 ratings.
4. **Create four worksheets:** Summary, Map, Line Chart and Aircraft.
5. **Assemble the dashboard** on a fixed 1500 × 800 canvas with the metric selector, five filters and a filter action.

### Interactivity guide

| Control | What it affects |
|---|---|
| **Pick a Metric** | Map, Line Chart and Aircraft chart (the Summary always shows all ratings) |
| **Date, Traveller Type, Seat Type, Aircraft** | All four worksheets |
| **Continent** | The Map only |
| **Click a month on the Line Chart** | Summary, Map and Aircraft chart |

---

## 🧮 Calculation Highlights

**Metric switcher**: the parameter holds a list of metric names, and this calculated field returns the matching rating column. Every chart averages `Metric Selected`, so adding a new metric only means adding one more `WHEN` branch.

```sql
CASE [Pick a Metric]
WHEN 'Overall Rating'       THEN [rating]
WHEN 'Cabin Staff Service'  THEN [cabin_staff_service]
WHEN 'Entertainment'        THEN [entertainment]
WHEN 'Food Beverages'       THEN [food_beverages]
WHEN 'Ground Service'       THEN [ground_service]
WHEN 'Seat Comfort'         THEN [seat_comfort]
WHEN 'Value For Money'      THEN [value_for_money]
END
```

**Dashboard filter action**: selecting a month on the Line Chart filters every other view, so a dip or spike can be investigated without leaving the page.

---

## 🛠️ Skills Demonstrated

| Category | Skills |
|---|---|
| **Data preparation** | Connecting CSV files, relating tables, grouping inconsistent values |
| **Calculations** | Parameter-driven calculated field (`CASE`), aggregation with `AVG` and `COUNT` |
| **Interactivity** | Parameter control, dashboard filters, filter action |
| **Visualisation** | Filled map, line chart, bar chart, text table |
| **Dashboard design** | Fixed-size layout, filter panel, consistent titles driven by the selected metric |
| **Business communication** | Turning review data into decision-ready views |

---

## 🚀 Getting Started

**Requirements:** Tableau Desktop or the free Tableau Public desktop app. The workbook was built with Tableau 2026.2, so use that version or later.

1. Download **customer-feedback-analysis.twb`**, **`ba-reviews.csv`** and ** countries.csv`** from this repository into the same folder.
2. Open the workbook in Tableau. If Tableau cannot find the data files, go to **Data → Airline Review → Edit Data Source…** and select the two CSV files from your folder.
3. Open the **Review Dashboard** sheet. Choose a metric, then use the filters and click a month on the line chart to explore.

> **Tip:** The Continent filter only affects the map. The date, traveller type, seat type and aircraft filters apply to every view.

---

## 📁 Repository Structure

```text
customer-feedback-analysis-tableau/
├── customer-feedback-analysis.twb         # Workbook: data model, calculations, dashboard
├── raw-data/
   └──ba-reviews.csv                       # Customer review data
   └──countries.csv                        # Country, continent and region reference table
├── images/
   └── dashboard-preview.png              # Dashboard screenshot used in this README
├── README.md
```

---

## 🔭 Potential Enhancements

- **Analyse the review text.** The review headline and comment fields are in the data but not yet used. Theme or sentiment analysis would explain *why* scores move.
- **Add a "would recommend" view** using the recommended field already in the data.
- **Use route, flight date and verified-trip fields** to compare routes, separate when customers flew from when they reviewed, and check verified against unverified reviews.
- **Add a minimum-reviews filter** so aircraft or countries with very few reviews can be hidden.
- **Publish to Tableau Public** to give the dashboard a shareable live link.

---

## 👤 Author

**Riffansari** · [GitHub](https://github.com/riffansari)

*This project is for portfolio and learning purposes.*
