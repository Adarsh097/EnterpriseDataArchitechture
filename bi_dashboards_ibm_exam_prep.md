# BI Dashboards with IBM Cognos Analytics and Google Looker — IBM Coursera — Complete Exam Prep

Covers every concept across the three modules: Business Intelligence fundamentals, IBM Cognos Analytics (platform, visualizations, dashboards, advanced features), Google Looker Studio (reports, data sources, visualizations, dashboards), and the final project.

---

## 📘 FOUNDATIONS — BI, Analytics, and Visualization Concepts

Before either tool, lock down the underlying ideas. Quiz questions often test concepts, not just button locations.

### F.1 Business Intelligence (BI)
- **BI** = technology-driven process of analyzing business data to help decision-makers make informed choices.
- Combines: data collection → storage → analysis → visualization → reporting.
- **Goal:** turn raw data into **actionable insights**.

### F.2 BI Analyst Role
- Collects data from multiple sources.
- Cleans and transforms data.
- Builds reports and dashboards.
- Identifies trends, KPIs, and anomalies.
- Communicates findings to non-technical stakeholders.

### F.3 Analytics Types (Gartner's 4)

| Type | Question it answers | Example |
|---|---|---|
| **Descriptive** | What happened? | "Sales last quarter were $2M." |
| **Diagnostic** | Why did it happen? | "Sales fell because of stock-outs in region X." |
| **Predictive** | What will happen? | "Next quarter sales likely $2.3M." |
| **Prescriptive** | What should we do? | "Increase marketing spend in region X by 15 %." |

### F.4 Key Terminology

| Term | Meaning |
|---|---|
| **KPI** | Key Performance Indicator — a measurable value tied to a business goal. |
| **Metric** | A quantifiable measure (revenue, visitors). |
| **Dimension** | Attribute used to slice data (date, region, product). Usually qualitative. |
| **Measure** | Numeric quantity being analyzed (sales, clicks). |
| **Aggregation** | Summarizing data (SUM, AVG, COUNT, MIN, MAX). |
| **Drill-down** | Going from summary to detail (Year → Quarter → Month). |
| **Drill-up / roll-up** | Going from detail to summary. |
| **Filter** | Restricts what data is shown. |
| **Data source** | Where the data comes from (file, database, cloud). |
| **Data refresh** | Updating the dashboard with new data. |

### F.5 Reports vs Dashboards

| Reports | Dashboards |
|---|---|
| Detailed, often tabular | Summary-focused, visual |
| Static or scheduled | Real-time or near real-time |
| Deep dive into one topic | At-a-glance monitoring of many KPIs |
| Answer specific business questions | Surface overall health of a process |

### F.6 Data Visualization Principles
- **Pick the right chart** for the task (see §F.7).
- **Less is more** — remove "chart junk" (unneeded gridlines, 3-D, excess color).
- Use **consistent color** (same category = same color across views).
- Use **color purposefully** — draw attention to what matters.
- **Order your categories** (largest to smallest) unless order is natural (time, alphabet).
- Make sure the chart has a clear **title, axis labels, and units**.
- Be accessibility-aware (color-blind-safe palettes, sufficient contrast).

### F.7 Chart Types — When to Use What

| Chart | Best for |
|---|---|
| **Bar / Column** | Comparing values across categories |
| **Line** | Trends over time |
| **Area** | Trends + cumulative volume |
| **Pie / Donut** | Part-to-whole (few slices only; < 5–6) |
| **Scatter** | Relationship between two numeric variables |
| **Bubble** | Three numeric dimensions (x, y, size) |
| **Histogram** | Distribution of a single numeric variable |
| **Box plot** | Distribution summary + outliers |
| **Heatmap** | Density/intensity across two dimensions |
| **Treemap** | Hierarchical part-to-whole |
| **Map (geo)** | Geographic patterns |
| **Filled map / choropleth** | Values by region |
| **Gauge / KPI card** | Single metric against a target |
| **Table / pivot table** | Precise values, many columns |
| **Sparkline** | Mini-trend inside a table cell |
| **Waterfall** | Positive/negative contributions to a total |
| **Funnel** | Drop-off through stages (sales, marketing) |

### F.8 Dashboard Design Best Practices
- Start with the **audience and question** — what decision does this dashboard drive?
- Put the **most important KPI top-left** (Western reading pattern).
- Group related visuals together.
- Keep layout **consistent** across pages.
- Limit to **5–9 visuals per page** to avoid overload.
- Use **interactive filters** rather than many static charts.
- Use a **title, date/time of last refresh, and data-source notes**.
- Make the dashboard **self-explanatory** — someone should understand it without you.

### F.9 Popular BI Tools (course mentions them for context)
- **IBM Cognos Analytics** — enterprise BI with AI assistant, strong for reporting & governed data.
- **Google Looker Studio** (formerly Google Data Studio) — free, cloud-based, strong with Google ecosystem.
- Others: Tableau, Power BI, Qlik Sense, Sisense, Spotfire.

---

## 📘 MODULE 1 — IBM Cognos Analytics

### 1.1 What Is IBM Cognos Analytics?
- Enterprise-grade, cloud-based (also on-prem) BI platform from IBM.
- Provides: dashboards, reports, data modeling, stories, AI-assisted insights.
- No coding required for most tasks — drag-and-drop.
- AI assistant helps generate visualizations from natural-language questions.

### 1.2 Getting Started
1. Sign up for a free IBM Cognos Analytics trial at `cognos-analytics.ibmcloud.com`.
2. Login → Welcome page.
3. Uploads and data connections stored under **Team content** or **My content**.

### 1.3 Cognos Navigation Pane (Left Sidebar)
| Icon | Purpose |
|---|---|
| **Home** | Dashboard of recent content |
| **Search** | Search across all content |
| **My content** | Your personal files |
| **Team content** | Shared files and samples |
| **Recent** | Recently opened items |
| **New (+)** | Create dashboard, report, data module, story, notebook, etc. |

### 1.4 Key Cognos Objects

| Object | Purpose |
|---|---|
| **Data asset / uploaded file** | CSV, Excel, etc. loaded into Cognos |
| **Data module** | Curated, governed data model (joins, calculations, hierarchies) |
| **Dashboard** | Interactive collection of visualizations |
| **Report** | Pixel-perfect, formatted output (often for print/PDF) |
| **Story** | Narrative sequence of dashboard scenes |
| **Exploration** | AI-driven data exploration workspace |
| **Notebook** | Jupyter-style notebook inside Cognos |

### 1.5 Connecting Data in Cognos
**Options:**
- Upload a file (CSV, Excel, TXT) directly.
- Connect to a database (Db2, PostgreSQL, MySQL, Oracle, Snowflake, etc.).
- Use a sample dataset (Team content → Samples).
- Create a **data module** to join multiple sources.

**To upload:**
New (+) → **Upload files** → select CSV/Excel → saved to **My content**.

### 1.6 Creating Visualizations (Three Main Methods)

**Method 1 — Start from a data asset:**
- Right-click the data file → **Create dashboard**.
- Drag fields onto a blank visualization slot.

**Method 2 — Start from a dashboard:**
- New (+) → Dashboard → choose template → add source → drag fields.

**Method 3 — Use AI-assisted "Assistant":**
- Ask a natural-language question like "Show sales by region for 2024."
- Cognos returns a recommended visualization.

### 1.7 The Dashboard Canvas
- **Template** — 1 tab or multi-tab, freeform or grid.
- **Tabs / pages** — multiple screens in a single dashboard.
- **Widgets / visualizations** — drag new ones from the **Visualizations panel**.
- **Fields panel** — shows columns from your data, split into:
  - **Dimensions** (qualitative — often blue)
  - **Measures** (numeric — often green)

### 1.8 Common Cognos Visualizations
Column, bar, line, area, pie, donut, map, packed/sunburst, scatter, bubble, treemap, crosstab, summary/KPI, heat map, radial, word cloud, hierarchy bubble. The full list lives in the **Visualizations** sidebar.

### 1.9 Adding Fields to a Visualization
Each viz type has "drop zones" such as:
- **X axis / Bars / Columns** — usually a dimension.
- **Y axis / Length / Height** — usually a measure.
- **Color / Series** — another dimension.
- **Size** — another measure (for bubble).
- **Tooltip** — extra fields shown on hover.

### 1.10 Filters in Cognos
- **Local filter** — filters one visualization.
- **Dashboard filter / Global filter** — filters entire tab or dashboard.
- **Top / bottom filters** — e.g., top 10 products by revenue.
- Create by dragging a field to the **Filters** shelf, or using the **Filter** icon.

### 1.11 Calculations
- **Calculated columns** — create a new field from existing ones.
  - Example: `Profit = Revenue - Cost`.
- **Summary / aggregate** — SUM, AVG, COUNT, MIN, MAX, DISTINCT COUNT.

### 1.12 Advanced Dashboard Features
- **Drill down / drill up** — navigate hierarchies (Year → Month → Day).
- **Drill through** — from one dashboard/report to another with context.
- **Navigation paths** — define custom drill hierarchies.
- **Conditional formatting** — color cells/bars by thresholds.
- **Widget actions** — clicking one visualization filters others (linked visualizations).
- **Forecasting** — built-in time-series predictions on line/area charts.
- **Statistical overlays** — trend lines, averages, targets.
- **AI Assistant** — natural language Q&A over data.
- **Notebooks** — embed Python/R analysis inside a dashboard.
- **Thumbnails & previews** — quick visual identification.

### 1.13 Sharing & Collaboration
- **Save** to My content or Team content.
- **Share link** with other Cognos users.
- **Export** dashboard or report as PDF.
- **Schedule** regular email delivery.
- **Embed** in external apps.
- Control with **permissions** (view, edit, run).

### 1.14 Cognos Keyboard/UI Tips
- Right-click almost any element → context menu with properties.
- "Properties" panel controls fonts, colors, titles, number formatting.
- Undo/Redo are your friends — use them liberally.
- Save early and save often — Cognos does not auto-save every dashboard type.

---

## 📘 MODULE 2 — Google Looker Studio

### 2.1 What Is Google Looker Studio?
- Free, cloud-based data visualization and reporting tool by Google.
- Formerly called **Google Data Studio**.
- Connects natively to Google products (Sheets, Analytics, Ads, BigQuery) and 800+ third-party sources via connectors.
- Reports are shareable via URL, similar to Google Docs/Sheets.

**Looker Studio vs Looker:**
- **Looker Studio** — self-serve reports/dashboards, free.
- **Looker** (Enterprise) — full BI platform with LookML modeling, governed analytics. Different product.

### 2.2 Access & Sign-In
- URL: `lookerstudio.google.com`.
- Sign in with a Google account (free).

### 2.3 Looker Studio Home Interface
- **Reports** — finished dashboards.
- **Data sources** — saved connections to data.
- **Explorer** — ad-hoc exploration (similar to Cognos exploration).
- **Templates** — pre-built reports to customize.
- **Create (+)** button to make a new report, data source, or exploration.

### 2.4 Core Concepts

| Object | Purpose |
|---|---|
| **Report** | A shareable dashboard with one or more pages |
| **Data source** | A connection to data with defined field types |
| **Connector** | Driver that links to a specific data platform |
| **Chart** | A single visualization |
| **Control** | Interactive filter widget on the report |
| **Page** | One screen within a multi-page report |

### 2.5 Connecting Data Sources
Create (+) → **Data source** → choose connector:
- **Google-native:** Google Sheets, Google Analytics, Google Ads, Search Console, BigQuery, YouTube Analytics, Campaign Manager, etc.
- **Databases:** MySQL, PostgreSQL, Microsoft SQL Server.
- **File upload:** CSV.
- **Community connectors:** Facebook Ads, Shopify, LinkedIn, etc. (third-party).

**Field setup in a data source:**
- **Dimensions** (green) vs **Metrics** (blue) — opposite color from Cognos, don't confuse on the exam.
- Configure **data type** (text, number, date, geo).
- Set default **aggregation** (sum, avg, count).
- Create **calculated fields** using Looker Studio formulas.

### 2.6 Creating a New Report
Create (+) → **Report** → select data source(s) → blank canvas.

**Report editor components:**
- **Top menu bar** — File, Edit, View, Insert, Page, Arrange, Resource, Help.
- **Toolbar** — Add chart, Add control, Add page, Text, Image, Shape, Line, URL embed.
- **Canvas** — where charts are placed.
- **Properties panel** — Setup (data/fields) and Style tabs on the right.
- **Data panel** — shows available fields from the report's data source.
- **Theme and Layout** — global look and page settings.

### 2.7 Adding Visualizations
Click **Add a chart** → pick type → drop on canvas → configure in right panel.

**Available chart types:**
Scorecard, Table, Pivot table, Time series, Line, Bar (stacked/100%/combo), Column, Pie, Donut, Geo map, Filled map, Google Map, Area, Bubble, Scatter, Tree map, Gauge, Bullet, Candlestick, Sankey, Waterfall, plus community-built charts.

### 2.8 Configuring a Chart — Setup Tab
- **Data source** — which source feeds this chart.
- **Date range dimension** — which field is the primary date.
- **Dimension(s)** — what to group by.
- **Breakdown dimension** — secondary grouping for stacked/series charts.
- **Metric(s)** — what to measure.
- **Sort** — default sort order.
- **Default date range** — time window applied.
- **Filter** — chart-level filter.

### 2.9 Configuring a Chart — Style Tab
- Series colors.
- Axis min/max, labels, gridlines.
- Font sizes and weights.
- Background, border, shadow.
- Number formatting (decimals, currency, %).
- Conditional formatting rules.

### 2.10 Controls (Interactive Filters)
Insert → **Control**:
- **Drop-down list** — single/multi-select values.
- **Fixed-size list** — visible list of choices.
- **Input box** — free-text filter.
- **Advanced filter** — "contains / starts with" etc.
- **Slider** — numeric range.
- **Checkbox** — boolean.
- **Date range control** — pick start/end dates.
- **Data control** — let viewers swap the data source.

Place controls in a **header** that's shared across pages for consistency.

### 2.11 Filters
- **Chart-level filter** — affects one chart.
- **Page-level filter** — affects all charts on a page.
- **Report-level filter** — affects every chart in the report.
- **Filter controls** — interactive; user-driven.

### 2.12 Calculated Fields
Create in the data source or inside a chart's properties.

**Example formulas:**
```
Profit  = Revenue - Cost
Margin  = (Revenue - Cost) / Revenue
Full Name = CONCAT(First, " ", Last)
Year    = YEAR(order_date)
Region Group = CASE
  WHEN Region IN ("East","West") THEN "US"
  ELSE "International"
END
```

### 2.13 Blending Data
Looker Studio can **blend up to 5 data sources** that share a join key.
- Resource → **Manage blends** → Add a blend → pick sources → define join keys → select fields.
- Useful when combining Google Sheets with Google Analytics, etc.

### 2.14 Date Range and Comparison
- **Default date range** — set per chart or per page.
- **Date range control** — lets viewers change it.
- **Comparison date range** — show previous period vs current (e.g., "vs previous period").

### 2.15 Advanced Features
- **Pages** — multi-page reports with navigation.
- **Theme customization** — colors, fonts, background (Theme and Layout panel).
- **Report templates** — start from pre-built designs.
- **Interactive actions** — clicking a value cross-filters others (enable "Apply filter" in chart properties).
- **Drill-down** — enable by listing a hierarchy of dimensions in the chart's Setup.
- **Embedded URLs/images** — for logos and external resources.
- **Viewer mode vs Edit mode** — test what your audience sees with the View button.

### 2.16 Sharing and Exporting
Top-right **Share** button → options:
- **Invite people** (view or edit) by email.
- **Get link** (anyone with link can view).
- **Schedule email delivery** (PDF attachment).
- **Download report** as PDF.
- **Embed** via iframe or embed code.
- **Manage access** for each page or control.

### 2.17 Looker Studio Best Practices
- Keep data sources well-named.
- Define calculated fields in the **data source** (once) rather than each chart.
- Use **blends** cautiously — performance degrades with many joined sources.
- Use a **consistent theme** across pages.
- Use **scorecards** for top KPIs and time series for trends.
- Test the report in **View mode** before sharing.

---

## 📘 MODULE 3 — Final Project Focus

Final project (peer-graded) asks you to build visualizations + a dashboard using either Cognos **or** Looker Studio.

### 3.1 Typical Requirements
- Load a provided dataset (often sales, HR, or survey data).
- Create **3–5 distinct visualizations** (at least different types).
- Assemble them on **a single dashboard**.
- Add **interactivity** (filters, controls, drill-down).
- **Share** the dashboard via link (public or with credentials).
- Submit the URL for peer review.

### 3.2 Winning Checklist
✔ **Meaningful title** at the top.  
✔ **KPIs / scorecards** near the top-left.  
✔ **Trend over time** (line or area).  
✔ **Breakdown** (bar/column or pie by category).  
✔ **Geographic** view if data has a location field.  
✔ **At least one interactive control** (date range, drop-down).  
✔ **Consistent color and font** throughout.  
✔ **Clear labels and units** on every axis.  
✔ **Filter** applied to remove nulls or invalid rows.  
✔ **Data source & refresh date** noted somewhere on the dashboard.

### 3.3 Step-by-Step in Cognos
1. Upload the CSV to **My content**.
2. Right-click → Create dashboard.
3. Drag **revenue** (measure) + **month** (dimension) → line chart.
4. Drag **sales by region** → column chart.
5. Drag **product mix** → treemap or pie.
6. Add a **summary / KPI** tile for total revenue.
7. Add a **filter** on year.
8. Format → Save → **Share**.

### 3.4 Step-by-Step in Looker Studio
1. Create → Data source → upload CSV or connect Google Sheet.
2. Check dimension/metric types, set aggregations.
3. Create → Report → pick the data source.
4. Add Scorecard for Total Revenue.
5. Add Time Series for Monthly Revenue.
6. Add Bar for Revenue by Region.
7. Add Pie or Table for Product Mix.
8. Insert a Date Range control + Drop-down Region filter.
9. Adjust theme (Theme & Layout).
10. Share → Get shareable link.

---

## 🎯 Quick Exam Cheat Sheet

**Concept recall:**
- BI stages: Collect → Store → Analyze → Visualize → Report.
- 4 analytics types: **Descriptive, Diagnostic, Predictive, Prescriptive.**
- Dimension = qualitative; Measure/Metric = numeric.
- Dashboards summarize; reports detail.
- KPI = metric with a target tied to business goal.
- Avoid pie charts with many slices — use bar instead.
- Use **line** for trends, **bar** for comparisons, **scatter** for correlation, **map** for geography.

**Cognos specifics:**
- Entry points: Home, Team content, My content, Recent, New (+).
- Build objects: Dashboard, Report, Story, Exploration, Notebook, Data module.
- Dimensions **blue**, measures **green** in the fields panel (opposite of Looker).
- AI Assistant answers natural-language questions.
- Drill-through navigates between dashboards with context.
- Save to My content (private) or Team content (shared).

**Looker Studio specifics:**
- URL: lookerstudio.google.com.
- Reports contain Pages; Data sources contain Fields; Connectors link to source systems.
- Dimensions **green**, metrics **blue** (opposite of Cognos — common trap).
- Calculated fields use a formula language (CASE, CONCAT, YEAR, etc.).
- Blend **up to 5** data sources.
- Controls = interactive filters for viewers.
- Share via link, email invite, schedule, or embed.

**Frequent exam traps:**
- Looker Studio and Looker are **different products**.
- "Looker Studio" (free) used to be called "Google Data Studio."
- Blue/green field color meaning **differs** between Cognos and Looker Studio.
- **Filter** limits rows before aggregation; **control** is the interactive widget users click.
- A **report** in Looker Studio = what Cognos calls a **dashboard** (terminology swap).
- In Cognos, a **report** specifically means pixel-perfect formatted output (different from a dashboard).
- "Drill-down" (inside one viz) is different from "drill-through" (to another target).
- Scorecards show a single KPI; gauges show a KPI vs a target range.
- Pie charts should have **≤ 5–6 slices**.

---

## ✍️ Practice Questions (try before peeking)

1. Which analytics type answers "why did sales drop last month"?
2. A column with values "North, South, East, West" is a _______ (dimension/measure).
3. You need to show sales trend over 12 months — which chart?
4. In Looker Studio, what's the maximum number of data sources you can blend?
5. In Cognos, what feature lets you ask questions in natural English and get charts?
6. What's the difference between a **filter** and a **control** in Looker Studio?
7. You want only the top 10 products by revenue in a bar chart. How?
8. A dashboard has 22 visuals on one page. What's the problem?
9. How do you share a Looker Studio report so anyone with the link can view?
10. In Cognos, where do you save a file so only you can see it?

**Answers:**

1. **Diagnostic.**
2. **Dimension** (qualitative).
3. **Line chart** (or area).
4. **5.**
5. **AI Assistant** (natural-language Q&A).
6. A **filter** is a rule you apply that restricts data (usually author-configured); a **control** is an interactive widget the **viewer** uses to filter in real time.
7. Use a **top-N filter** sorted by revenue, N = 10. In Cognos: filter shelf → top/bottom. In Looker Studio: set a filter `Revenue > X` or sort descending with row limit 10.
8. **Cognitive overload** — too many visuals. Best practice is 5–9 per page; split into multiple pages/tabs.
9. Click **Share** (top-right) → **Manage access** → set to "Anyone with the link — Viewer" → copy and send the link.
10. **My content**. (Team content is shared; My content is private.)

---

## 🧠 Memorization Aids

**Chart-type mnemonic — "BLPSM for most cases":**
- **B**ar — compare categories
- **L**ine — trend over time
- **P**ie — part-to-whole (few slices)
- **S**catter — relationship between two numerics
- **M**ap — geography

**Cognos vs Looker cheat couplet:**
> *Cognos: blue is a label, green gives the weight.*
> *Looker: green is a label, blue gives the weight.*

(Dimensions blue in Cognos, green in Looker Studio; metrics flipped.)

**BI role reminder:** *Collect, Clean, Analyze, Visualize, Communicate.*

---

Good luck! The single best way to prepare is to actually open both tools, load a sample dataset, and build the same dashboard in each — the differences in terminology and workflow will stick immediately. Both platforms are free to try.
