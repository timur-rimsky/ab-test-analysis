# A/B Test Analysis for Online School Conversion Rate

## Project Overview

This project analyzes the results of an A/B test for an online school course page.

Users were randomly divided into two groups:

* **Control group** — users who saw the old version of the course page.
* **Test group** — users who saw the new version of the course page.

The main goal of the project is to compare the conversion rate to payment between the two groups and determine whether the new page version performs better than the old one.

The analysis includes data cleaning, exploratory data analysis, conversion rate comparison, statistical hypothesis testing, p-value interpretation, confidence interval calculation, and business impact estimation.

---

## Business Problem

The online school wants to increase the conversion rate from page visit to payment.

A new version of the course page was created, but before implementing it for all users, the company needs to understand whether it actually improves conversion.

It is not enough to simply compare conversion percentages between the control and test groups. The observed difference may be caused by random variation. Therefore, this project checks whether the difference in conversion rates is statistically significant and whether the new version can be recommended for implementation from a business point of view.

---

## Dataset

The project uses a synthetic dataset that simulates the results of an A/B test for an online school course page.

Each row represents one unique user who visited the course page during the experiment.

The dataset was generated for educational and portfolio purposes.

### Columns

| Column           | Description                                                      |
| ---------------- | ---------------------------------------------------------------- |
| `user_id`        | Unique user identifier                                           |
| `group`          | Experiment group: `control` or `test`                            |
| `landing_page`   | Page version shown to the user: `old_page` or `new_page`         |
| `visit_date`     | Date when the user visited the course page                       |
| `converted`      | Conversion status: `1` if the user made a payment, `0` otherwise |
| `payment_date`   | Date of payment, if the user converted                           |
| `course_price`   | Course price shown to the user                                   |
| `traffic_source` | Source of traffic                                                |
| `device`         | User device type                                                 |
| `country`        | User country                                                     |

---

## Tools and Libraries

* Python
* pandas
* numpy
* matplotlib
* scipy
* statsmodels
* Jupyter Notebook

---

## Project Structure

```text
ab-test-analysis/
│
├── ab_test_analysis.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Methodology

The analysis follows these steps:

1. Project overview and business problem definition
2. Synthetic dataset generation
3. Data overview
4. Data cleaning
5. Exploratory data analysis
6. Control and test group comparison
7. Conversion rate analysis
8. Statistical hypothesis formulation
9. Two-proportion z-test
10. P-value interpretation
11. Confidence interval calculation
12. Business impact estimation
13. Final recommendation

---

## Key Results

| Metric          | Control Group | Test Group |
| --------------- | ------------: | ---------: |
| Users           |          2500 |       2500 |
| Conversions     |           213 |        283 |
| Conversion Rate |         8.52% |     11.32% |

The test group showed a higher conversion rate than the control group.

### Difference Between Groups

| Metric                  |                   Value |
| ----------------------- | ----------------------: |
| Absolute difference     | +2.80 percentage points |
| Relative increase       |                 +32.86% |
| P-value                 |                  0.0009 |
| 95% Confidence Interval |          1.14% to 4.46% |

The p-value is below the significance level of 0.05. Therefore, the difference between the control and test groups is statistically significant.

The confidence interval does not include zero, which also supports the conclusion that the new page version has a positive effect on conversion rate.

---

## Business Impact

The observed uplift of 2.8 percentage points may lead to a meaningful increase in the number of paying users.

For example, if the online school receives 10,000 visitors per month, the new page version may generate approximately:

* **280 additional conversions**
* **3,394,440 in estimated additional gross revenue**

This estimated revenue should be interpreted as additional gross revenue before marketing, operational, and implementation costs.

---

## Final Conclusion

The A/B test showed that the new version of the course page performed better than the old version.

The test group conversion rate was higher than the control group conversion rate. The difference was statistically significant, and the confidence interval supported a positive effect.

From a business perspective, the new page version can be recommended for implementation.

However, after implementation, the company should continue monitoring key metrics such as conversion rate, revenue, traffic quality, and user behavior to make sure that the positive effect remains stable over time.

---

## Next Steps

Possible next steps:

1. Continue monitoring conversion rate after implementation.
2. Analyze revenue, average order value, and customer retention.
3. Check whether the effect remains stable across traffic sources and device types.
4. Run additional A/B tests for other funnel elements.
5. Collect qualitative feedback from users.
6. Repeat the experiment on a larger sample if business risks are high.

---

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/timur-rimsky/ab-test-analysis.git
```

2. Open the project folder:

```bash
cd ab-test-analysis
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Open the notebook:

```bash
jupyter notebook ab_test_analysis.ipynb
```

5. Run all cells.

---

## Author

**Timur Rimsky**

* GitHub: [timur-rimsky](https://github.com/timur-rimsky)
* Telegram: [@timur_rimsky](https://t.me/timur_rimsky)
* Email: [timur.rimsky@gmail.com](mailto:timur.rimsky@gmail.com)
