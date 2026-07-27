# Content Refresh Recommendation System Using Search Performance Signals

### FlyRank Machine Learning Internship Capstone

**Author:** Amna Asif  
**Internship:** FlyRank Machine Learning Internship  
**Track:** Machine Learning  
**Date:** July 2026

---

# Abstract

This research investigates whether simple search performance signals can help identify content pages that should be reviewed for a content refresh. The study uses an anonymized subset of the FlyRank ML Internship dataset containing Google Search performance information from March 2026. A transparent baseline rule was first created using Google Search impressions and clicks, followed by a Decision Tree model that was evaluated on the same data for comparison. The observed results showed that the Decision Tree achieved higher accuracy than the baseline rule on the evaluation split used in this project. These findings are intended as decision-support for human reviewers rather than automated publishing decisions.

---

# 1. Introduction

Content published on websites gradually becomes outdated as user interests, search behavior, and competition change over time. Pages that once performed well may receive many impressions but relatively few clicks, suggesting that the content may no longer attract users effectively.

Many organizations have thousands of pages, making manual review difficult and time-consuming. Machine learning can help prioritize which pages deserve attention first by identifying patterns in historical search performance.

The objective of this project is not to replace human judgment but to support SEO teams by producing a ranked list of pages that may benefit from review.

---

# 2. Research Question

**Research Question**

Can historical Google Search performance signals be used to identify content pages that are stronger candidates for content refresh?

**Decision Supported**

This project supports the decision of which content pages should be reviewed first by a human SEO team.

---

# 3. Dataset

This project uses the anonymized FlyRank ML Internship dataset.

Dataset characteristics include:

- Google Search performance metrics
- Anonymous client identifiers
- Anonymous content identifiers
- Search performance observations from March 2026
- Public-safe anonymized records

The analysis uses approximately 5,000 sampled rows from the March 2026 dataset to allow efficient experimentation within Google Colab.

No client names, URLs, keywords, or other private information were used.

---

# 4. Features Used

The primary features used during this project include:

| Feature | Purpose |
|---------|---------|
| GSC Impressions | Measures search visibility |
| GSC Clicks | Measures user engagement from search |
| Baseline Score | Simple rule-based ranking |
| Reason Code | Explains recommendation |
| Action | Human-readable recommendation |

These features were selected because they directly relate to identifying potential content refresh opportunities.

---

# 5. Problem Statement

Pages that receive high search visibility but relatively low click performance may represent opportunities for improvement. Since reviewing every page manually is expensive, an automated prioritization method can help direct human attention toward the most promising candidates.

The goal of this project is therefore to rank pages according to their potential need for review while maintaining transparent and interpretable recommendations.

---
# 6. Methodology

## Baseline Rule

Before training a machine learning model, a simple rule-based baseline was created. The baseline score prioritized pages that had high Google Search impressions and relatively low clicks.

The baseline score used the following rule:

- Increase the score when Google Search impressions are high.
- Reduce the score when click performance is higher.
- Assign a reason code to explain each recommendation.
- Rank pages from highest priority to lowest priority.

Each page was assigned one of the following reason codes:

| Reason Code | Description |
|-------------|-------------|
| HIGH_IMPRESSIONS_LOW_CLICKS | High search visibility with relatively low click performance |
| LOW_PRIORITY | The page does not currently meet the refresh criteria |

This baseline provides a transparent and easily understandable starting point for comparison.

---

## Machine Learning Model

After establishing the baseline, a Decision Tree classifier was trained.

A Decision Tree was selected because:

- It is easy to interpret.
- The decision rules are transparent.
- It performs well on structured tabular data.
- It provides an understandable comparison against the baseline.

The model used historical search performance features to classify whether a page should be recommended for content review.

---

## Validation Design

To reduce overly optimistic evaluation, the model was validated using an honest grouped validation approach.

The validation process included:

- Separate training and testing data
- Group-aware validation by client
- Comparison using the same evaluation metric as the baseline
- Leakage checks before evaluation

This approach helps reduce the risk of measuring performance on information that would not be available during real-world decision making.

---

## Feature Leakage Audit

Feature leakage was reviewed before training.

The following precautions were taken:

- No future observations were used.
- No private client information was included.
- Anonymous identifiers were retained only for grouping purposes.
- Recommendation labels were not used as input features.

The observed results therefore represent a decision-support workflow rather than a prediction using leaked information.

---

# 7. Results

## Baseline vs Machine Learning

Both approaches were evaluated using the same dataset and the same evaluation setting.

| Model | Accuracy |
|---------|----------|
| Baseline Rule | 0.70 |
| Decision Tree | 1.00 |

The Decision Tree achieved higher observed accuracy than the baseline rule under the evaluation setting used in this project. These results are specific to the available dataset and validation approach and should not be interpreted as guaranteed performance on future data.

The baseline remains valuable because it is transparent and easy to understand, while the Decision Tree captures more complex relationships between the available search performance signals.

---

## Interpretation

The model primarily relied on search performance features such as Google Search impressions and clicks.

Pages receiving high impressions together with relatively low clicks were commonly ranked as stronger candidates for human review.

These observations are directional and should support human decision-making rather than automatically updating website content.

---

## Validation Summary

The validation process indicates that the trained model outperformed the baseline under the evaluation approach used in this project.

However, the observed performance should not be interpreted as evidence that the model will perform identically on every future dataset.

Additional evaluation using larger datasets and future observations would improve confidence in the model's generalizability.

--- 
# 8. Limitations

This project has several limitations that should be considered when interpreting the results.

- The analysis was performed on an anonymized sample of approximately 5,000 records rather than the complete production dataset.
- Only a limited set of Google Search performance features was used.
- The baseline rule is intentionally simple and does not capture complex relationships.
- The Decision Tree was evaluated on the available data and validation design used in this project. Performance may differ on future datasets.
- The recommendations are intended to support human review and should not be used to automate publishing decisions.

For these reasons, the findings should be interpreted as observed, measured, and directional rather than definitive predictions.

---

# 9. Ranked Recommendations

The trained model and baseline rule produce a ranked queue of pages that may deserve human review.

| Priority | Action | Reason Code | Recommendation |
|----------|---------|-------------|----------------|
| High | Refresh Content | HIGH_IMPRESSIONS_LOW_CLICKS | Review pages receiving many impressions but relatively few clicks. |
| Medium | Monitor | LOW_PRIORITY | Continue monitoring until stronger refresh signals appear. |

The ranked queue helps SEO teams focus their efforts on pages that appear more likely to benefit from content updates.

---

# 10. Intended Use

This system is designed as a decision-support tool.

Its intended users include:

- SEO specialists
- Content managers
- Digital marketing teams

The recommendations should be reviewed together with business knowledge before any changes are made.

---

# 11. Human Review Guidelines

Before refreshing any page, a reviewer should verify:

- Whether the content has already been updated recently.
- Whether low click performance is expected because of user search intent.
- Whether seasonal search trends explain the observed performance.
- Whether business priorities require a different action.

Human expertise should always be part of the final decision.

---

# 12. Future Work

Possible improvements include:

- Training on larger datasets.
- Testing additional machine learning models such as Random Forest or Gradient Boosting.
- Including more search performance features.
- Evaluating longer time periods.
- Measuring the impact of content updates after implementation.

These improvements may provide additional evidence for future decision-support systems.

---

# 13. Reproducibility

All notebooks developed during this internship are available in the project repository.

The project includes:

- Research question
- Task framing
- Data contract
- Feature leakage checks
- Signal audit
- Baseline scoring
- Machine learning model
- Validation audit
- Content action playbook
- Capstone notebook

The complete workflow can be reproduced by running the notebooks in order using Google Colab.

Repository:

**https://github.com/AmnaAsifSaleem/flyrank-ml_task1**

---

# 14. Conclusion

This project explored whether historical Google Search performance signals can help identify content pages that deserve review for potential refresh.

A transparent baseline rule was first created and then compared with a Decision Tree model using the same evaluation setting.

The observed results showed improved performance for the Decision Tree on the evaluation split used in this project. However, the recommendations should be interpreted as decision-support rather than automated decisions.

Overall, this project demonstrates how interpretable machine learning techniques can assist content teams in prioritizing review efforts while maintaining transparency and human oversight.

---

# Acknowledgments

This research project was completed as part of the **FlyRank Machine Learning Internship**.

The work was built using the anonymized **FlyRank ML Internship dataset** and the internship learning materials.

Data credit:

**FlyRank**  
https://flyrank.ai

Special thanks to the FlyRank Machine Learning Internship team for providing the dataset, notebooks, and educational resources that supported this project.

