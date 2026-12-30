# Retail Customer Segmentation Using RFM Features

Which customers should a retailer protect, develop or win back first?

Loyal high-value customers are **38.5% of the training customers and 85.9% of their net spend**.

**[Try the live app](https://customer-segment-finder.vercel.app)**: move one customer across the segments, segment an invoice file in your browser, or ask questions about the results. [App code](https://github.com/YoussefSaeed1/customer-segment-finder).

![Share of customers and net spend by segment](report/segment_value.png)

## Segments (K-Means, k = 4, 4,672 training customers)

| Segment | Customers | Net spend | Median days since last purchase | Median invoices | Median spend | Action |
|---|---|---|---|---|---|---|
| Loyal high-value | 38.5% | 85.9% | 37 | 8 | £2,809 | Protect |
| New | 29.8% | 7.8% | 58 | 2 | £509 | Second-purchase offer, or product recommendations for repeat buyers |
| Lapsed | 29.1% | 5.5% | 443 | 1 | £334 | Low-cost win-back |
| High-return | 2.5% | 0.9% | 275 | 3 | £442 | Find out why goods come back |

## K-Means against a Gaussian Mixture Model

| Measure | K-Means | GMM (full covariance) |
|---|---|---|
| Silhouette, test customers | **0.341** | 0.064 |
| Davies–Bouldin, test customers (lower is better) | **1.012** | 1.931 |
| Stability over 20 bootstrap refits (mean ARI) | **0.976** | 0.714 |

K-Means also wins without the return rate (0.310 against 0.160) and with R, F and M only (0.357 against 0.099). The gap depends on the shape of the GMM clusters: with round clusters and the same 10 starts as K-Means, a GMM comes close (test silhouette 0.329) and finds almost the same groups. K-Means is kept as the simpler model.

The choice does not depend on the test customers or on one split: K-Means also has the highest silhouette on the training customers alone (0.345, against 0.334 for the best GMM) and in ten other customer splits.

## Do the segments hold up later?

The customers were split 80/20 again and the segments rebuilt on the data before 10 June 2011 only, then compared with what the same customers bought in the next six months.

| Segment | Test customers | Bought again | Share of later net spend |
|---|---|---|---|
| Loyal high-value | 387 | 75.2% | 84.0% |
| New | 358 | 42.5% | 12.2% |
| High-return | 16 | 37.5% | 0.3% |
| Lapsed | 225 | 29.3% | 3.5% |

With only 16 test customers, the high-return share is a rough estimate. The features and the log transformations were chosen on the earlier data alone, and are the same as on the full period.

A simple RFM score is linked even more strongly to buying again (Cramér's V 0.494 against 0.382). This is an association, not a test of predictive accuracy. The segments describe what kind of customer each one is.

## Method

1. Split the customers 80/20 before any processing, by purchase-frequency band.
2. Clean 1,067,371 lines with four fixed rules and subtract returns from spend.
3. Reduce ten candidate features to six with a Spearman filter and VIF.
4. Log-transform and scale on the training customers only, then fit both models.
5. Compare quality, generalisation, stability and interpretability.
6. Check the segments against the purchases of the next six months.

## Files

| Path | Content |
|---|---|
| `2- Task 2/Split Files` | Customer split |
| `3- Task 3` | Cleaning and feature selection |
| `4- Task 4` | K-Means and GMM |
| `5- Task 5` | Model comparison and later purchases |
| `report` | [Final report](report/Final_Report.pdf) and [presentation](report/Presentation.pdf) |

## Run

```
pip install -r requirements.txt
```

Run the notebooks in order, from Task 2 to Task 5. The dataset is downloaded from UCI if no local copy is found.

## Limits

The segments were not tested in a real campaign, they overlap at their borders (a silhouette of 0.34 is a weak structure), and the data come from one UK retailer.

## Data

Chen, D. (2012). *Online Retail II*. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D. Licensed under CC BY 4.0.
