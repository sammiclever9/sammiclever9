# Samuel Bediako

**Applied Statistics · Data Engineering · Data Science · Business Intelligence**

I build reproducible data solutions that turn complex information into trustworthy analysis and clear business decisions. My background spans statistical modeling, AWS data pipelines, applied machine learning and interactive reporting.

- **Statistics & ML:** R, Python, regression, experimental design, predictive modeling and model evaluation.
- **Data engineering:** SQL, Python, PySpark, DuckDB, Parquet, AWS S3, Glue and Lambda.
- **Analytics & reporting:** Power BI, Tableau and Excel; reproducibility, data quality and results communication.

[Personal portfolio](https://sammiclever9.github.io/) · [CleverStreams LLC](https://cleverstreams.knitcinch256.chatgpt.site/)

## Project portfolio

Nine public analytics and engineering projects, grouped by application. Each repository describes its methodology, evidence and how to explore or reproduce the results. For tagged releases, the download links point to the latest stable version; when a tagged release does not exist, the ZIP is pinned to the verified source commit. When a Power BI `.pbix` is available, it is linked separately; for editable `.pbip` projects, download the entire ZIP and follow the report setup instructions.

## Manufacturing & operations intelligence · CleverStreams LLC

These are independent demonstrations, not client deployments. Public benchmark and synthetic data are identified explicitly.

### Production Data Engineering Intelligence

*Python · SQLite SQL · PySpark · Power BI*

Built a deterministic synthetic factory ledger that preserves raw deliveries, resolves revisions and duplicates, quarantines conflicts and reconciles machine counts, packaging, work in process and recorded scrap. SQL and PySpark reproduced the same 133 audit records, 128 hourly slots and 16 shifts; **9 shifts were complete, 7 withheld**. Across complete shifts, −4 signed units versus 32 absolute residual units highlights how differences can cancel. Includes 15 passing tests, an interactive drill-through Studio and editable Power BI report.

**[Project repository](https://github.com/sammiclever9/production-data-engineering-intelligence)** · [Download source (.zip, fe3e2f5)](https://github.com/sammiclever9/production-data-engineering-intelligence/archive/fe3e2f543f5549da329e359d52ecc37ab3d647d7.zip) · [Interactive studio](https://cleverstreams.knitcinch256.chatgpt.site/production-data-engineering-studio.html) · [Power BI report setup](https://github.com/sammiclever9/production-data-engineering-intelligence/tree/fe3e2f543f5549da329e359d52ecc37ab3d647d7/powerbi)

### Plant Energy Intelligence

*Python · SQLite · Gradient boosting · Power BI*

Transformed 35,040 public steel-plant meter readings into 8,760 hourly observations and evaluated a day-ahead energy forecast. Held-out November–December 2018 MAE was **33.83 versus 48.19 kWh** for the prior-week baseline, a 29.79% reduction in forecast error over 1,464 hours (not energy savings). Includes chronological validation, uncertainty calibration and an interactive browser replay and Power BI report.

**[Project repository](https://github.com/sammiclever9/plant-energy-intelligence)** · [Download source (.zip, be0aa30)](https://github.com/sammiclever9/plant-energy-intelligence/archive/be0aa3075ad5852b72c4932e3abe38a86babc696.zip) · [Interactive studio](https://cleverstreams.knitcinch256.chatgpt.site/plant-energy-studio.html) · [Power BI report setup](https://github.com/sammiclever9/plant-energy-intelligence/tree/be0aa3075ad5852b72c4932e3abe38a86babc696/powerbi)

### Predictive Maintenance Intelligence

*Python · SQL · Isolation Forest · Vibration features · Power BI*

Replayed one real University of Cincinnati IMS bearing experiment hosted by NASA, extracting features from vibration signals and comparing RMS with Isolation Forest. For the bearing with a documented endpoint fault, the first RMS and Isolation Forest alerts came **66 h 20 min and 64 h 20 min** before the last recording, respectively; both methods produced six review episodes and alerted on all three companion bearings. A single historical run demonstrates inspection prioritization, not field diagnosis or remaining useful life.

**[Project repository](https://github.com/sammiclever9/predictive-maintenance-intelligence)** · [Download source (.zip, a7c8eda)](https://github.com/sammiclever9/predictive-maintenance-intelligence/archive/a7c8eda098b82cb44abbe01ebc267bb8032fa6d2.zip) · [Interactive studio](https://cleverstreams.knitcinch256.chatgpt.site/predictive-maintenance-studio.html) · [Power BI report setup](https://github.com/sammiclever9/predictive-maintenance-intelligence/tree/a7c8eda098b82cb44abbe01ebc267bb8032fa6d2/powerbi)

## Data engineering & predictive analytics

### Retail Sales Data Pipeline

*Python · DuckDB SQL · Parquet · Power BI*

Converted UCI Online Retail transactions into reproducible reporting tables. Reconciled **23,195 merchandise documents** and **4,362 identified customers**; all eleven output and validation CSVs reproduced. Cancellations are separated from positive orders, and missing customer IDs remain in merchandise totals without being treated as identified customers.

**[Project repository](https://github.com/sammiclever9/retail-sales-data-pipeline)** · [Release v1.0.0](https://github.com/sammiclever9/retail-sales-data-pipeline/releases/tag/v1.0.0) · [Download v1.0.0 (.zip)](https://github.com/sammiclever9/retail-sales-data-pipeline/archive/refs/tags/v1.0.0.zip) · [Download Power BI (.pbix)](https://raw.githubusercontent.com/sammiclever9/retail-sales-data-pipeline/v1.0.0/dashboard/retail-sales-dashboard.pbix)

### Data Loading Factorial Experiment

*R · DuckDB · Parquet · Experimental design · Power BI*

Designed a randomized, blocked 2×2×2 factorial experiment with 40 warm-cache runs, comparing CSV versus Parquet, columns read and row count. Parquet was faster in all four matched row/column settings, about **3–44×**; its geometric-mean load time was 8.6% of CSV’s (95% CI 8.2–8.9%). Predictions were made before testing; three of five were correct. Results apply to the tested machine and workload.

**[Project repository](https://github.com/sammiclever9/data-loading-factorial-experiment)** · [Download source (.zip, 5191c14)](https://github.com/sammiclever9/data-loading-factorial-experiment/archive/5191c14402e2e78bcbba3baac9aaf0018ea34d21.zip) · [Download Power BI (.pbix)](https://raw.githubusercontent.com/sammiclever9/data-loading-factorial-experiment/5191c14402e2e78bcbba3baac9aaf0018ea34d21/data-loading-dashboard.pbix)

### Bike-Rental Demand Forecasting

*Python · Time-series features · Regression · Power BI*

Built rolling one-hour forecasts using rental history, calendar features and temporal model selection. Compared eight methods on 4,328 common validation hours; the selected weekday-hour regression achieved **MAE 40.42 versus 62.61** on 4,306 held-out hours, a 35.4% reduction. Missing hours remain missing rather than being imputed as zero.

**[Project repository](https://github.com/sammiclever9/bike-rental-demand-forecasting)** · [Release v1.0.0](https://github.com/sammiclever9/bike-rental-demand-forecasting/releases/tag/v1.0.0) · [Download v1.0.0 (.zip)](https://github.com/sammiclever9/bike-rental-demand-forecasting/archive/refs/tags/v1.0.0.zip) · [Download Power BI (.pbix)](https://raw.githubusercontent.com/sammiclever9/bike-rental-demand-forecasting/v1.0.0/bike-rental-demand-dashboard.pbix)

## Applied statistics & decision science

### Email Campaign Incrementality

*R · Randomized experiments · Bootstrap · Power BI*

Analyzed a randomized email experiment involving 64,000 customers over two weeks. Versus no-email control, the men’s and women’s campaigns increased estimated conversion by **0.681 and 0.311 percentage points**, respectively, with incremental spending of $0.770 and $0.424 per assigned customer. Includes individual confidence intervals, Holm-adjusted tests and reproducible validation.

**[Project repository](https://github.com/sammiclever9/email-campaign-incrementality)** · [Release v1.2.0](https://github.com/sammiclever9/email-campaign-incrementality/releases/tag/v1.2.0) · [Download v1.2.0 (.zip)](https://github.com/sammiclever9/email-campaign-incrementality/archive/refs/tags/v1.2.0.zip) · [Download Power BI (.pbix)](https://raw.githubusercontent.com/sammiclever9/email-campaign-incrementality/v1.2.0/email-campaign-dashboard.pbix)

### Drinking Water Compliance

*R · DuckDB SQL · Parquet · Power BI*

Analyzed EPA-reported health-based drinking-water violations across eight Great Lakes states. **342 of 11,202 systems** with positive reported populations and known flags (3.05%) had a reported violation; 17 reported-zero-population systems were handled separately. Includes state-adjusted estimates, confidence intervals and automated R-versus-SQL checks.

**[Project repository](https://github.com/sammiclever9/drinking-water-compliance)** · [Release v1.3.0](https://github.com/sammiclever9/drinking-water-compliance/releases/tag/v1.3.0) · [Download v1.3.0 (.zip)](https://github.com/sammiclever9/drinking-water-compliance/archive/refs/tags/v1.3.0.zip) · [Download Power BI (.pbix)](https://raw.githubusercontent.com/sammiclever9/drinking-water-compliance/v1.3.0/power_bi/drinking-water-compliance.pbix)

### Heart Failure Survival Analysis

*R · Kaplan–Meier · Cox regression · Power BI*

Analyzed 299 patients in the public UCI Heart Failure Clinical Records dataset. Estimated 90-day survival was **76.3%**; an exploratory analysis after day 30 found an adjusted hazard ratio of 3.42 (95% CI 1.69–6.95) for ejection fraction ≤30% versus ≥45%. Includes proportional hazards checks; these are observational associations, not causal or clinical recommendations.

**[Project repository](https://github.com/sammiclever9/heart-failure-survival-analysis)** · [Download source (.zip, fd4b596)](https://github.com/sammiclever9/heart-failure-survival-analysis/archive/fd4b596909add6e127b446b9a6a2c791524779bf.zip) · [Download Power BI (.pbix)](https://raw.githubusercontent.com/sammiclever9/heart-failure-survival-analysis/fd4b596909add6e127b446b9a6a2c791524779bf/heart-failure-dashboard.pbix)

## Portfolio website

An interactive personal portfolio presenting my projects, dashboard previews and professional background, with category filters, a results slideshow and a browser-based project editor.

**[Visit the portfolio](https://sammiclever9.github.io/)** · **[Project repository](https://github.com/sammiclever9/sammiclever9.github.io)** · [Download source (.zip, aa27496)](https://github.com/sammiclever9/sammiclever9.github.io/archive/aa27496e89c653d95b8352ab12fa537cb8ae707c.zip)
