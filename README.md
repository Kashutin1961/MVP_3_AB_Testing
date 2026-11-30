# MVP-3: A/B Testing Techniques and Methods

_SkillFactory Data Science Program_

Thematic repository dedicated to studying A/B testing methodology, experimental design, statistical hypothesis testing, user segmentation strategies, Bayesian approaches, and practical techniques for evaluating product changes in real-world IT environments.

## Goal

Learn the principles of A/B testing and experimentation, understand how to correctly design and conduct experiments, evaluate the statistical significance of results, avoid common pitfalls, and make reliable data-driven decisions based on user behavior and business metrics.

## Topics Covered

- Introduction to A/B Testing
- Experimental Design
- Control and Test Groups
- Randomization Techniques
- Statistical Hypothesis Testing
- Type I and Type II Errors
- Statistical Significance
- p-values and Confidence Intervals
- Sample Size Estimation
- Power Analysis
- Sequential Testing
- Common A/B Testing Mistakes
- Data Quality and Bias Detection
- Bayesian A/B Testing
- Multi-Armed Bandits
- Multiple Hypothesis Testing
- Bonferroni and FDR Corrections
- Product Metrics and KPI Evaluation
- Experiment Analysis and Interpretation
- Making Business Decisions from Experiment Results

## Repository Structure

```text
docs/           Documentation and study notes
notebooks/      Jupyter notebooks
src/            Python source code
data/           Datasets
presentations/  Course presentations
experiments/    Experimental work
reports/        A/B test reports and findings
```

## Environment

Environment is managed through Conda:

```bash
conda env create -f environment.yml
conda activate sf_mvp3
```

## Recommended Technology Stack

- Python
- Pandas
- NumPy
- SciPy
- Statsmodels
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Learning Outcomes

By completing this module, I will be able to:

- Understand the purpose and business value of A/B testing
- Design statistically valid experiments
- Correctly separate users into test and control groups
- Avoid common experimental design mistakes
- Calculate sample sizes and experiment duration
- Apply classical statistical tests for A/B experiments
- Interpret p-values, confidence intervals, and effect sizes
- Analyze experiment results using real-world datasets
- Apply Bayesian approaches to hypothesis testing
- Use multi-armed bandit methods for adaptive experimentation
- Perform multiple hypothesis testing corrections
- Evaluate product changes using key business metrics
- Draw reliable conclusions from experimental results
- Make data-driven product decisions based on evidence

## Module Overview

A/B testing is one of the fundamental tools used by modern IT companies to validate product hypotheses and assess the impact of changes before large-scale deployment.

A typical A/B test consists of:

1. Dividing users into two groups:
   - **Control Group** - receives the current version of a product or algorithm.
   - **Test Group** - receives the modified version.

2. Running the experiment for a predefined period of time.

3. Measuring key metrics and comparing results between groups.

4. Determining whether observed differences are statistically significant.

5. Making an informed decision about whether the proposed change should be implemented.

Throughout this module, special attention is given to experimental validity, statistical rigor, bias prevention, and practical interpretation of results in production environments.

## Skills Acquired

### Knowledge

- What A/B testing is and where it is applied
- Different types of A/B experiments and their use cases
- Common mistakes encountered during experimentation
- Principles of forming control and test groups
- Bayesian multi-armed bandit algorithms
- Methods for correcting multiple hypothesis testing

### Practical Skills

- Correctly organize experimental groups
- Conduct different types of A/B tests
- Evaluate product hypotheses using statistical methods
- Apply Bayesian multi-armed bandits
- Perform multiple hypothesis testing corrections
- Analyze experimental data
- Interpret statistical results
- Formulate evidence-based product recommendations

## Author

**Evgeny Kashutin**

GitHub: **Kashutin1961**

Repository: https://github.com/Kashutin1961/MVP_3_AB_Testing
