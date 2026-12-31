# Samuel Bediako

**Applied Statistics · Data Engineering · Data Science · Business Intelligence**

I build reproducible data solutions that turn complex information into trustworthy analysis and clear business decisions. My background spans statistical modeling, AWS data pipelines, applied machine learning and interactive reporting.

- **Statistics & ML:** R, Python, regression, experimental design, predictive modeling and model evaluation.
- **Data engineering:** SQL, Python, PySpark, DuckDB, Parquet, AWS S3, Glue and Lambda.
- **Analytics & reporting:** Power BI, Tableau and Excel; reproducibility, data quality and results communication.

[Personal portfolio](https://sammiclever9.github.io/) · [CleverStreams LLC](https://cleverstreams.com/)

## Project portfolio

Thirteen public analytics and engineering projects, grouped by application. Each repository describes its methodology, evidence and how to explore or reproduce the results. For tagged releases, the download links point to the latest stable version; when a tagged release does not exist, the ZIP is pinned to the verified source commit. When a Power BI `.pbix` is available, it is linked separately; for editable `.pbip` projects, download the entire ZIP and follow the report setup instructions.

## Applied research labs

These independent studies use public research data or explicitly synthetic scenarios. Each has a short decision brief and an interactive studio.

### Retail Conversion Intelligence

*Python · SQL · scikit-learn*

If an analyst can review only 100 completed shopping sessions a month, how many buyers does the model put on that list? In November, **47 of the top 100 sessions** ended in a purchase, compared with 25.35 expected from 100 random reviews. In December, **25 of the top 100** ended in a purchase, compared with 12.51 expected. The Capacity Monitor shows how the result changes at 50, 100, 250 and 500 reviews. It counts purchases that already happened, not sales caused by an intervention.

The V1.0 model was evaluated on 4,725 held-out sessions and achieved **0.342 average precision versus 0.207** for a constant score. Its October cutoff flagged 967 sessions and captured 357 of 976 purchases. V1.1 uses the same November and December sessions to examine review capacity and calibration; it is not a new validation sample.

**[Project repository](https://github.com/sammiclever9/retail-conversion-intelligence)** · [Intelligence Hub](https://sammiclever9.github.io/studios/retail-conversion-intelligence/index.html) · [Launch Studio](https://sammiclever9.github.io/studios/retail-conversion-intelligence/studio.html) · [Capacity Monitor](https://sammiclever9.github.io/studios/retail-conversion-intelligence/monitor.html) · [V1.1 release notes](https://github.com/sammiclever9/retail-conversion-intelligence/releases/tag/v1.1.0) · [Download V1.1 source (.zip)](https://github.com/sammiclever9/retail-conversion-intelligence/archive/011f143eea1f509a3ba231acfdaa681a9b009752.zip) · [V1.0 baseline](https://github.com/sammiclever9/retail-conversion-intelligence/releases/tag/v1.0.0) · [Compare versions](https://github.com/sammiclever9/retail-conversion-intelligence/compare/v1.0.0...v1.1.0)

### Marketplace Experimentation Intelligence

*Python · Randomized switchback trials · Monte Carlo simulation*

How big should the next dispatch trial be? V1.1 tests 224 designs against two conditions: increase conversion and rule out 0.35 or more additional late orders per 100 eligible arrivals. Assuming 1.50 more orders and 0.15 more late orders per 100 arrivals, **480 zone-day pairs** was the first tested reference design whose lower simulation interval bound cleared the 80% target. Both checks passed in **86.18%** of 5,000 simulations (95% Monte Carlo interval: 85.20% to 87.11%). With greater variability, even 640 pairs reached only 68.52%.

The V1.0 switchback is a separate synthetic experiment. Across 160 zone-day pairs, conversion rose 2.23 percentage points (95% interval: 1.31 to 3.14), but the upper limit for extra late orders was 0.62 per 100 arrivals. The experiment could not rule out harm above the 0.35 margin. V1.1 helps plan another trial; it does not change the decision to hold expansion.

**[Project repository](https://github.com/sammiclever9/marketplace-experimentation-intelligence)** · [Intelligence Hub](https://sammiclever9.github.io/studios/marketplace-experimentation-intelligence/index.html) · [Launch Studio](https://sammiclever9.github.io/studios/marketplace-experimentation-intelligence/studio.html) · [Trial Planner](https://sammiclever9.github.io/studios/marketplace-experimentation-intelligence/planner.html) · [V1.1 release notes](https://github.com/sammiclever9/marketplace-experimentation-intelligence/releases/tag/v1.1.0) · [Download V1.1 code (.zip)](https://github.com/sammiclever9/marketplace-experimentation-intelligence/archive/b0ef5bca9c7aafbe3bd39f3274d64ac2d37923d5.zip) · [V1.0 baseline](https://github.com/sammiclever9/marketplace-experimentation-intelligence/releases/tag/v1.0.0) · [Compare versions](https://github.com/sammiclever9/marketplace-experimentation-intelligence/compare/v1.0.0...v1.1.0)

### Follow-up Lens: Survival & Missingness

*Kaplan-Meier · Cox regression · Multiple imputation*

In a historical study of 228 adults with advanced lung cancer, 47 participants lacked a meal-calorie measurement but had the other information needed for an adjusted model. Filling in those measurements by multiple imputation retained **227 participants instead of 180**. The estimated hazard ratio per 250 additional meal kcal was 0.989 (95% CI 0.888-1.103) with imputation versus 0.984 (0.880-1.101) among complete cases.

What if the missing values were systematically lower or higher? The V1.1 Sensitivity Explorer varies those 47 imputed values from 60% lower to 60% higher in 10-point steps, then caps extreme values at fixed limits. Recorded values stay unchanged. The adjusted hazard ratio ranged from **0.987 to 1.001**. Every 95% interval included 1. This is a check on assumptions within the original cohort, not evidence that diet helps or harms patients.

**[Project repository](https://github.com/sammiclever9/survival-missingness-intelligence)** · [Intelligence Hub](https://sammiclever9.github.io/studios/survival-missingness-intelligence/index.html) · [Launch Studio](https://sammiclever9.github.io/studios/survival-missingness-intelligence/studio.html) · [Sensitivity Explorer](https://sammiclever9.github.io/studios/survival-missingness-intelligence/sensitivity.html) · [V1.1 release notes](https://github.com/sammiclever9/survival-missingness-intelligence/releases/tag/v1.1.0) · [Download V1.1 source (.zip)](https://github.com/sammiclever9/survival-missingness-intelligence/archive/f43c68d343a2c53ddb567c38e3de432034cd4710.zip) · [V1.0 baseline](https://github.com/sammiclever9/survival-missingness-intelligence/releases/tag/v1.0.0) · [Compare versions](https://github.com/sammiclever9/survival-missingness-intelligence/compare/v1.0.0...v1.1.0)

## Manufacturing & operations intelligence · CleverStreams LLC

These are independent demonstrations, not client deployments. Public benchmark and synthetic data are identified explicitly.

### Production Data Engineering Intelligence

*Python · SQLite SQL · PySpark · Power BI*

Built a deterministic synthetic factory ledger that preserves raw deliveries, resolves revisions and duplicates, quarantines conflicts and reconciles machine counts, packaging, work in process and recorded scrap. SQL and PySpark reproduced the same 133 audit records, 128 hourly slots and 16 shifts; **9 shifts were complete, 7 withheld**. Across complete shifts, −4 signed units versus 32 absolute residual units highlights how differences can cancel. Includes 15 passing tests, an interactive drill-through Studio and editable Power BI report.

**[Project repository](https://github.com/sammiclever9/production-data-engineering-intelligence)** · [Download source (.zip, fe3e2f5)](https://github.com/sammiclever9/production-data-engineering-intelligence/archive/fe3e2f543f5549da329e359d52ecc37ab3d647d7.zip) · [Interactive studio](https://cleverstreams.com/production-data-engineering-studio.html) · [Power BI report setup](https://github.com/sammiclever9/production-data-engineering-intelligence/tree/fe3e2f543f5549da329e359d52ecc37ab3d647d7/powerbi)

### Plant Energy Intelligence

*Python · SQLite · Gradient boosting · Power BI*

Transformed 35,040 public steel-plant meter readings into 8,760 hourly observations and evaluated a day-ahead energy forecast. Held-out November–December 2018 MAE was **33.83 versus 48.19 kWh** for the prior-week baseline, a 29.79% reduction in forecast error over 1,464 hours (not energy savings). Includes chronological validation, uncertainty calibration and an interactive browser replay and Power BI report.

**[Project repository](https://github.com/sammiclever9/plant-energy-intelligence)** · [Download source (.zip, be0aa30)](https://github.com/sammiclever9/plant-energy-intelligence/archive/be0aa3075ad5852b72c4932e3abe38a86babc696.zip) · [Interactive studio](https://cleverstreams.com/plant-energy-studio.html) · [Power BI report setup](https://github.com/sammiclever9/plant-energy-intelligence/tree/be0aa3075ad5852b72c4932e3abe38a86babc696/powerbi)

### Predictive Maintenance Intelligence

*Python · SQL · Isolation Forest · Vibration features · Power BI*

Replayed one real University of Cincinnati IMS bearing experiment hosted by NASA, extracting features from vibration signals and comparing RMS with Isolation Forest. For the bearing with a documented endpoint fault, the first RMS and Isolation Forest alerts came **66 h 20 min and 64 h 20 min** before the last recording, respectively; both methods produced six review episodes and alerted on all three companion bearings. A single historical run demonstrates inspection prioritization, not field diagnosis or remaining useful life.

**[Project repository](https://github.com/sammiclever9/predictive-maintenance-intelligence)** · [Download source (.zip, a7c8eda)](https://github.com/sammiclever9/predictive-maintenance-intelligence/archive/a7c8eda098b82cb44abbe01ebc267bb8032fa6d2.zip) · [Interactive studio](https://cleverstreams.com/predictive-maintenance-studio.html) · [Power BI report setup](https://github.com/sammiclever9/predictive-maintenance-intelligence/tree/a7c8eda098b82cb44abbe01ebc267bb8032fa6d2/powerbi)

## Data engineering & predictive analytics

### High-Volume Pipeline Throughput Lab

*Python · Multipart transfers · Recovery testing · Data integrity*

What do you gain by resuming an interrupted upload instead of restarting? In **V1.1**, resuming saved **64 MiB** of repeat payload after 8 of 33 parts had arrived and **192 MiB** after 24 parts. All 16 outputs passed the same full-file and record-count checks. After interruption, median paired restart-to-resume time ratios through independent audit were 0.987 early and 1.057 late. Resuming consistently reduced repeat traffic in this study, not elapsed time.

The **V1.0** baseline compared one sender with four on the same 4.5 million synthetic records. At 20 ms of added wait per part, the median paired speedup was 2.49x through commit and 1.37x including an independent audit. Both experiments ran on one host, not on a production network or AWS.

**[Project repository](https://github.com/sammiclever9/high-volume-pipeline-throughput-lab)** · [Intelligence Hub](https://sammiclever9.github.io/studios/high-volume-pipeline-throughput-lab/index.html) · [Launch Studio](https://sammiclever9.github.io/studios/high-volume-pipeline-throughput-lab/studio.html) · [V1.1 release notes](https://github.com/sammiclever9/high-volume-pipeline-throughput-lab/releases/tag/v1.1.0) · [Download V1.1 code (.zip)](https://github.com/sammiclever9/high-volume-pipeline-throughput-lab/archive/refs/tags/v1.1.0.zip) · [Download synthetic data (258.8 MiB)](https://github.com/sammiclever9/high-volume-pipeline-throughput-lab/releases/download/v1.1.0/synthetic.tsv.gz) · [V1.0 baseline](https://github.com/sammiclever9/high-volume-pipeline-throughput-lab/releases/tag/v1.0.0)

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
