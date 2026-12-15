# Samuel Bediako

Applied Statistics · Data Engineering · Data Science· Business Intelligence

My background spans statistical modeling, AWS data pipelines, and reporting. 
I’m building a portfolio that shows how to turn raw data into reproducible analysis 
and explain the findings to people making decisions.

- **Statistics and machine learning:** Regression, hypothesis testing, and supervised and unsupervised learning in R and Python.
- **Data engineering:** SQL, Python, and ETL with AWS Glue, Lambda, and S3.
- **Analytics and reporting:** Tableau, Power BI, and Excel for communicating findings to business teams.

## Featured projects

### Drinking Water Compliance

Analyzed reported health-based drinking water violations across eight Great Lakes states using R, DuckDB SQL, and Power BI. Includes statistical modeling, confidence intervals, reproducible SQL summaries, and automated R-versus-SQL consistency checks.

Among 11,202 systems with positive reported populations, 342 were flagged (3.05%). Reported-zero populations are documented separately, with 0 of 17 flagged.

[Explore the project](https://github.com/sammiclever9/drinking-water-compliance) · [Download v1.3.0](https://github.com/sammiclever9/drinking-water-compliance/releases/tag/v1.3.0)


### Email Campaign Incrementality

Analyzed a randomized email experiment involving 64,000 customers
using R and Power BI, with reproducible results and documented
validation.

- **Primary - purchase conversion:** Estimated increases of
  0.681 percentage points for the men's campaign and 0.311
  percentage points for the women's campaign versus no email.
- **Secondary - spending:** Estimated additional revenue of
  $0.770 and $0.424 per assigned customer, respectively,
  including customers who spent zero.

Includes individual 95% confidence intervals, Holm-adjusted
tests within each outcome, an editable Power BI dashboard,
and a GitHub Actions workflow that verifies results automatically
on relevant pushes and pull requests, with manual execution available.

[Explore the project](https://github.com/sammiclever9/email-campaign-incrementality) . [Download v1.2.0](https://github.com/sammiclever9/email-campaign-incrementality/releases/tag/v1.2.0)


### Bike-Rental Demand Forecasting

Built rolling one-hour forecasts using Python, rental-history
features, calendar information, and chronological evaluation.

- **Validation:** Compared eight methods on 4,328 common hours
  before selecting the weekday-hour regression.
- **Held-out test:** Achieved MAE 40.42 versus 62.61 for the
  previous-week baseline, a 35.4% reduction across 4,306 hours.

Includes source audits, lag-timing checks, verified reproduction,
and separate Power BI pages for model selection and test performance.

[Explore the project](https://github.com/sammiclever9/bike-rental-demand-forecasting) · [Download v1.0.0](https://github.com/sammiclever9/bike-rental-demand-forecasting/releases/tag/v1.0.0)


### Retail Sales Data Pipeline

[Repository](https://github.com/sammiclever9/retail-sales-data-pipeline) |
[Release v1.0.0](https://github.com/sammiclever9/retail-sales-data-pipeline/releases/tag/v1.0.0)

Built a reproducible Python, DuckDB SQL, and Parquet pipeline with a
two-page Power BI dashboard. Reconciled 23,195 merchandise documents
and 4,362 identified customers, with all eleven reporting and validation
CSVs reproduced in a fresh-download test.

Missing customer IDs remain included in merchandise totals and are
reported separately from identified-customer activity. Cancellation
documents remain separate from positive purchase orders.
