# Predicting Late Deliveries in Olist E-Commerce

**Supply Chain & Fulfillment Analytics Report**  
*An order-level analytics approach to fulfillment risk*

**Prepared by:** Hyejung Jung  
**Course:** BAN 6003 — Data Management and Analytics Integration  
**Institution:** The University of Texas at San Antonio  
**Date:** December 2026

## 1. Executive Summary

Late deliveries can create operational inefficiencies and negatively affect customer experience. This report examines historical Olist e-commerce orders to identify higher-risk orders and geographic areas that warrant further investigation by fulfillment, operations, and supply chain teams.

Nine source tables were profiled and six were integrated into an order-level analytical base table (ABT) containing 25,000 orders and 37 columns. Of these, 24,222 orders had defined delivery outcomes suitable for modeling. Seven classification strategies were evaluated using logistic regression, decision trees, class weighting, and threshold optimization.

| Key performance indicator | Result |
|---|---:|
| Orders in final ABT | 25,000 |
| Orders eligible for modeling | 24,222 |
| Historical late delivery rate | 7.92% |
| Selected model recall (test set) | 47.92% |
| Selected model precision (test set) | 16.47% |
| Selected model flag rate (test set) | 23.05% |
| Share of late deliveries in SP and RJ | 51.04% |

The optimized balanced decision tree identified nearly half of actual late deliveries while flagging approximately 23% of test orders. Flagged orders had roughly twice the concentration of late deliveries as the overall test population. Geographic analysis also identified São Paulo (SP) and Rio de Janeiro (RJ) as priorities for further investigation.

**Recommended decision:** Consider a limited, human-reviewed pilot rather than full deployment. Validate the model on newer orders, confirm actual review capacity and feature availability, and assess whether intervention benefits justify review costs. The model still misses 200 of 384 actual late deliveries in the test set.

## 2. Business Problem and Analytical Objectives

The central business question is: **What factors are associated with late delivery, and how can these insights help identify higher-risk orders and geographic areas for fulfillment improvement?**

The analysis supports two complementary decisions: prioritizing orders for additional operational review and identifying regions where distribution performance should be investigated. It does not establish the need for a new fulfillment center or determine an optimal facility location.

## 3. Data and Analytical Foundation

The analysis uses the Olist e-commerce dataset supplied for the course project. The unit of analysis is one order, identified by `order_id`.

| Source tables | Grain and analytical role |
|---|---|
| Orders and customers | Order and order-specific customer records; status, dates, and location |
| Items, payments, and reviews | Multiple records per order; aggregated before joining |
| Geolocation | ZIP-prefix geographic summary joined to customer location |
| Products, sellers, and category translations | Profiled for quality and context; additional attributes not directly integrated into the final ABT |

### Data preparation and quality controls

ZIP prefixes were standardized, date fields converted, and missing values, duplicates, and suspicious numerical values investigated. Item, payment, and review records were aggregated to order level before integration to prevent row multiplication. Unusual but plausible values were retained rather than automatically removed.

Late delivery is defined as an actual delivery timestamp later than the estimated delivery timestamp, for delivered orders with both dates. The 778 orders without a defined target remain in the ABT but are excluded from modeling.

| Validation measure | Result |
|---|---:|
| ABT rows | 25,000 |
| Unique order IDs | 25,000 |
| Defined delivery targets | 24,222 |
| Defined review targets | 24,797 |
| Data dictionary coverage | 37 of 37 columns |
| SQL and Pandas validation counts | Matched |
| Exported ABT content validation | Passed |

SQL count agreement verifies structural totals, not every individual field. The notebook also validates join integrity and exported ABT contents. Saved SQL results support execution without a live Neon connection.

## 4. Modeling Approach

### Decision point and predictors

The intended decision point is order placement. Eleven predictors cover estimated delivery days, purchase month and weekday, customer state and coordinates, item count, total item price, total freight, unique products, and unique sellers.

Actual delivery dates, final order status, review outcomes, individual identifiers, and payment variables are excluded from prediction to reduce leakage. The availability of all selected predictors at order placement still requires confirmation.

| Population | Orders | Purpose |
|---|---:|---|
| Training | 14,532 | Fit preprocessing and models |
| Validation | 4,845 | Compare thresholds and select strategy |
| Test | 4,845 | Evaluate final strategies |
| **Total** | **24,222** | Eligible delivered orders |

### Model design and selection

A majority-class baseline predicts every order as on time. Logistic regression provides a linear classification benchmark, while a depth-limited decision tree captures nonlinear relationships. Class weights increase the importance of the minority class, which represents only 7.92% of eligible orders. Missing coordinates are imputed and categorical variables encoded using training-fitted preprocessing.

Thresholds were compared on the validation set to maximize recall subject to an illustrative 25% review-rate limit. The selected balanced decision tree uses a threshold of 0.60. This capacity limit is a planning assumption, not an observed staffing constraint, and the model score should not be interpreted as a calibrated probability.

Recall measures the share of actual late orders detected; precision measures the share of flagged orders actually late; flag rate measures the share of all orders requiring review. Accuracy and F1-score provide complementary measures, but accuracy alone is misleading for this imbalanced target.

## 5. Model Performance and Operational Trade-offs

All seven strategies were evaluated on the same test set.

| Strategy | Accuracy | Precision | Recall | F1-score | Flag rate |
|---|---:|---:|---:|---:|---:|
| Majority-class baseline | 92.07% | 0.00% | 0.00% | 0.00% | 0.00% |
| Logistic regression | 92.03% | 0.00% | 0.00% | 0.00% | 0.04% |
| Decision tree | 91.87% | 14.29% | 0.52% | 1.01% | 0.29% |
| Balanced logistic regression | 63.82% | 13.10% | 63.28% | 21.71% | 38.29% |
| Balanced decision tree | 69.18% | 14.43% | 58.59% | 23.16% | 32.18% |
| Optimized balanced logistic regression | 77.34% | 15.94% | 43.49% | 23.32% | 21.63% |
| **Optimized balanced decision tree** | **76.62%** | **16.47%** | **47.92%** | **24.52%** | **23.05%** |

![Test-set classification performance](../outputs/olist_model_performance.png)

*Figure 1. Test-set performance across seven classification strategies. Source: final project notebook.*

The baseline achieves 92.07% accuracy but detects no late orders. Class weighting improves recall substantially, but both default balanced models exceed the assumed 25% review-rate limit. Threshold optimization reduces the review workload while retaining some of the detection benefit.

### Selected model: operational implications

| Review decision | Actually late | Actually on time | Total |
|---|---:|---:|---:|
| Flagged | 184 | 933 | 1,117 |
| Not flagged | 200 | 3,528 | 3,728 |
| **Total** | **384** | **4,461** | **4,845** |

![Test-set confusion matrices](../outputs/olist_confusion_matrices.png)

*Figure 2. Confusion matrices for all seven strategies. Source: final project notebook.*

Flagged orders have a late delivery rate of 16.47%, compared with 7.93% across the test set. Compared with the default balanced tree, threshold optimization reduces alerts from 1,559 to 1,117 while recall declines from 58.59% to 47.92%. This is a workload-versus-detection trade-off, not a demonstrated cost saving. The 933 false alerts and 200 missed late deliveries make human review and further validation essential.

## 6. Geographic and Predictive Findings

### Regional fulfillment performance

Geographic priorities should reflect both the frequency of late deliveries and the number of orders affected. SP and RJ together account for 979 of 1,918 late orders (51.04%). RJ combines substantial order volume with a relatively high late rate.

| State | Eligible orders | Late orders | Late rate |
|---|---:|---:|---:|
| São Paulo (SP) | 10,135 | 575 | 5.67% |
| Rio de Janeiro (RJ) | 3,183 | 404 | 12.69% |
| Minas Gerais (MG) | 2,861 | 156 | 5.45% |
| Bahia (BA) | 812 | 115 | 14.16% |
| Rio Grande do Sul (RS) | 1,379 | 104 | 7.54% |
| Alagoas (AL) | 104 | 24 | 23.08% |

*The first five states have the largest late-order counts; AL is included to illustrate the distinction between rate and volume.*

AL has a high late rate but a much smaller number of affected orders. Small regional samples also introduce uncertainty. The results support regional diagnostic investigation, not a conclusion that geography causes delays.

### Predictive drivers

Validation-set permutation importance, measured using average precision, identifies the following leading predictors:

| Predictor | Mean importance |
|---|---:|
| Estimated delivery days | 0.0639 |
| Purchase month | 0.0602 |
| Customer longitude | 0.0545 |
| Total freight | 0.0188 |
| Customer latitude | 0.0139 |
| Customer state | 0.0073 |

These scores describe predictive usefulness, not causal effects or the direction of risk. The findings motivate further investigation into delivery estimates, seasonal patterns, and regional shipping conditions.

## 7. Business Recommendations

### Recommendation 1 — Pilot a targeted order review queue

Use the optimized tree as a screening tool to help fulfillment teams check shipping schedules and potential issues. Confirm that the review team can handle the workload and that intervention benefits exceed review costs before deployment.

### Recommendation 2 — Investigate regional fulfillment performance

Prioritize diagnostic reviews of SP and RJ because they account for approximately half of historical late deliveries. Examine distribution capacity, carrier performance, and transportation routes. Additional operational and cost data are needed before making facility investment decisions.

### Recommendation 3 — Improve delivery planning and scheduling

Investigate estimated delivery dates, monthly patterns, and regional shipping conditions, guided by the most useful predictive features. Additional operational data and controlled tests are needed to determine which changes actually improve delivery reliability.

### Proposed implementation and monitoring

| Stage | Suggested owner | Decision or measurement |
|---|---|---|
| Validate | Analytics team | Time-based evaluation, feature availability, regional error rates |
| Pilot | Fulfillment operations | Human review queue; monitor precision, recall, flag rate, and review effort |
| Evaluate | Operations leadership | Compare delivery outcomes and intervention costs; revise threshold or discontinue |

These stages are proposed next steps, not activities completed during the project. No financial return or reduction in late deliveries has been measured.

## 8. Limitations and Responsible Use

- **Coverage and timing:** The model excludes 778 orders without defined delivery outcomes. Random splitting may not reflect future conditions; temporal validation is needed. Timestamp-based late delivery may differ from a calendar-date definition.
- **Operational context:** Warehouse capacity, routes, carrier performance, disruptions, and costs are unavailable. Feature importance and geographic patterns do not establish causality. The assumed review capacity is unverified.
- **Model errors:** The selected model produces 933 false alerts and misses 200 late orders in the test set. Unflagged orders should not be considered risk-free.
- **Fairness and privacy:** Evaluate regional performance and fairness before deployment. Protect customer identifiers and location information. Use predictions to provide additional support, not to cancel orders, restrict access, or reduce service quality.

## 9. Conclusion

The project establishes a reproducible order-level analytical foundation and demonstrates how a capacity-constrained classification strategy can support fulfillment risk screening. The strongest practical next step is a carefully monitored pilot combined with regional investigation, rather than automatic decisions or major capital investment.

## 10. Supporting Materials and Reproducibility

Source: Olist course dataset and final project notebook, Sections 3–12. The following files provide the underlying analysis, documentation, and supporting results.

| Deliverable | Description |
|---|---|
| [Final notebook](../notebooks/olist_project_starter.ipynb) | Full analysis, code, and saved results |
| [HTML notebook report](olist_project_starter.html) | Standalone notebook export |
| [Data documentation](../data/README.md) | Source table descriptions |
| [Final ABT](../outputs/olist_final_abt.csv) | Order-level analytical dataset |
| [Data dictionary](../outputs/olist_data_dictionary.csv) | Documentation of all 37 columns |
| [Model metrics](../outputs/olist_model_metrics.csv) | Seven-strategy evaluation results |
| [Regional summary](../outputs/olist_state_delivery_summary.csv) | Delivery performance by state |
| [SQL validation](../outputs/sql_results/olist_abt_validation.csv) | Saved SQL validation counts |
| [Python dependencies](../requirements.txt) | Reproducibility requirements |

## AI Use Disclosure

ChatGPT assisted with workflow organization, code suggestions, troubleshooting, modeling explanations, and documentation in the original project. It also assisted in drafting and formatting this supplemental report from the completed notebook. The report should be reviewed by the author before sharing.
