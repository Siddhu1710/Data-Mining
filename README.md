# Data Mining

Lab work and final coursework for the CMM510 Data Mining module at Robert Gordon University. Everything is written in R, mostly with the `caret` package.

Each folder holds the R Markdown source (`.Rmd`), the knitted report (`.html`) and most of the data files the lab uses.

## Final coursework: glioma grade prediction

The coursework predicts whether a brain tumour is a lower-grade glioma (LGG) or glioblastoma (GBM) from clinical details and gene mutations. The data covers 839 patients from The Cancer Genome Atlas: 487 LGG and 352 GBM.

Models were trained on 80% of the data using 10-fold cross-validation repeated three times, then tested on the remaining 167 patients. Always predicting LGG would score 0.581.

| Model | CV accuracy | Test accuracy | Test kappa | GBM cases missed (of 70) |
|:--|--:|--:|--:|--:|
| k-nearest neighbours (k = 14) | 0.868 | **0.874** | **0.746** | 6 |
| CART | 0.862 | 0.868 | 0.736 | 5 |
| Random forest | 0.869 | 0.868 | 0.735 | 6 |
| C5.0 tree | 0.867 | 0.856 | 0.710 | 8 |
| Bagged CART | 0.836 | 0.850 | 0.697 | 9 |
| Boosted C5.0 | 0.859 | 0.838 | 0.671 | 11 |
| Naive Bayes | 0.837 | 0.814 | 0.635 | 4 |

- kNN had the highest test accuracy, but the confidence intervals overlap, so no model is clearly the best.
- Naive Bayes missed the fewest GBM cases, but it also wrongly labelled 27 LGG patients as GBM, the most of any model.
- IDH1 mutation was the most important feature and forms the first split in both the C5.0 and CART trees.
- Boosted C5.0 and bagged CART did not improve on the single trees.

The report also covers k-means clustering and class imbalance.

Files: [source](Final%20CourseWork/Data%20Mining%20CourseWork.Rmd) · [report](Final%20CourseWork/Data-Mining-CourseWork.html) · [data](Final%20CourseWork/TCGA_InfoWithGrade.csv)

Dataset: E. Tasci et al., *Glioma Grading Clinical and Mutation Features*, UCI Machine Learning Repository, 2022. https://doi.org/10.24432/C5R62J

## Weekly labs

| Week | Topic | What it covers | Files |
|:--|:--|:--|:--|
| 1 | Data frames and R Markdown | Creating, loading, subsetting and editing data frames | [source](1.%20R%20Markdown%20Demo/labweek1.Rmd) · [report](1.%20R%20Markdown%20Demo/labweek1.html) |
| 2 | Classification with caret | Factor levels, C5.0 trees and rules, CART, train and test sets | [source](2.%20Decision%20Trees%20Entropy/week2.Rmd) · [report](2.%20Decision%20Trees%20Entropy/week2.html) |
| 3 | Decision tree tuning | Missing values, pruning, `minCases`, winnowing, variable importance, the `cp` parameter | [source](3.%20Decision%20Tree/week%203.Rmd) · [report](3.%20Decision%20Tree/week-3.html) |
| 4 | Model evaluation | Repeated cross-validation, leave-one-out, accuracy and kappa, comparing six tree algorithms | [source](4.%20Evaluation/week4.Rmd) · [report](4.%20Evaluation/week4.html) |
| 5 | k-nearest neighbours | Choosing k, normalisation, standardisation, one-hot encoding | [report](5.%20KNN/week5.html) (see note) |
| 6 | Clustering | k-means, k-medoids and hierarchical clustering of Delta's aircraft, with elbow and silhouette plots | [source](6.%20Clustering/week6.Rmd) · [report](6.%20Clustering/week6.html) |
| 7 | Association rules | Apriori on the Groceries data, redundant rules, filtering and plotting rules | [source](7.%20Associative%20Rules/lab7.Rmd) · [report](7.%20Associative%20Rules/lab7.html) |
| 8 | Ensemble learning | Boosting, bagging, random forest and stacking on the Ionosphere data | [source](8.%20Meta%20Learners/lab8.Rmd) · [report](8.%20Meta%20Learners/lab8.html) |
| 9 | Naive Bayes | Laplace smoothing, kernel tuning, comparison with other classifiers | [source](9.%20Naive%20Bayes/contactLenses.Rmd) · [report](9.%20Naive%20Bayes/contactLenses.html) |
| 10 | Imbalanced data | Why accuracy misleads on a 99:1 class split, extreme imbalance, clustering | [source](10.%20Imbalanced%20Data/week%2010.Rmd) · [report](10.%20Imbalanced%20Data/week-10.html) |

**Week 5 note:** the `lab5.Rmd` file in that folder is a linear regression lab, not the source of the kNN report. Its data files are in the Data Science Development repository.

## Running the code

GitHub shows `.html` files as raw code, so download a report and open it in a browser to read it.

To run a lab, install R and RStudio, then install the packages:

```r
install.packages(c(
  "rmarkdown", "caret", "C50", "rpart", "rattle", "partykit", "mlbench",
  "naivebayes", "randomForest", "gbm", "caretEnsemble", "xgboost", "MASS",
  "cluster", "fpc", "pvclust", "rgl", "arules", "arulesViz",
  "RColorBrewer", "scales", "ggplot2", "lattice"
))
```

Open the `.Rmd` file in RStudio and click **Knit**. Week 1 reads two files from a path on the original computer, so change those to `datasets/consumptionDM.csv` and `datasets/labor.csv` first.

## Related repository

[Data Science Development](https://github.com/Siddhu1710/Data-Science-Development)
