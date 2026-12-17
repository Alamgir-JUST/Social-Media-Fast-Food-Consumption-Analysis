# Social Media Fast-Food Content and Eating Behaviors in Young Adults in Bangladesh

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Google Colab](https://img.shields.io/badge/Google-Colab-orange)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-green)
![Research](https://img.shields.io/badge/Research-Public%20Health-red)
![Sample Size](https://img.shields.io/badge/Sample%20Size-390-purple)

## Overview

This repository provides the reproducible statistical analysis and exploratory machine-learning workflow supporting a cross-sectional study of social media-related content and fast-food consumption among young adults recruited in Bangladesh.

The study examines self-reported frequency of seeing fast-food content on social media, craving, daily social media use, and associated eating-related outcomes.

The original survey contained 419 responses. Following eligibility screening, 29 respondents younger than 18 years were excluded, resulting in an analytical sample of 390 adults aged 18–30 years.

Data were collected between 15 July and 15 September 2025 through non-probability online recruitment.

The findings characterize associations within the sampled population and do not establish causality, national representativeness, or prospective predictive validity.

## Repository Structure

```text
Social-Media-Fast-Food-Consumption-Analysis/
│
├── README.md
├── Fast_Food.ipynb
└── Final_Adult_Analysis_Submission_Package.zip
```

| File | Description |
|---|---|
| `Fast_Food.ipynb` | Complete statistical analysis and machine-learning notebook |
| `Final_Adult_Analysis_Submission_Package.zip` | Aggregate analytical results, statistical tables, SVG figures, model diagnostics, and reproducibility documentation |
| `README.md` | Repository documentation and usage instructions |

**The participant-level survey dataset is not publicly distributed through this repository.**

## Research Objectives

- Examine associations between self-reported frequency of seeing fast-food content and weekly fast-food consumption.
- Investigate self-reported purchase or consumption after seeing fast-food content on social media.
- Assess adult respondents' perceptions of social media influence on teenagers' eating habits.
- Evaluate associations involving daily social media usage and self-reported craving.
- Compare the exploratory predictive performance of Logistic Regression and Random Forest.
- Assess the robustness of the findings through alternative analytical specifications and sensitivity analyses.

## Dataset Overview

| Characteristic | Description |
|---|---|
| Original survey responses | 419 |
| Excluded participants under 18 | 29 |
| Eligible adult participants | 390 |
| Age range | 18–30 years |
| Study setting | Bangladesh |
| Data collection period | July–September 2025 |
| Study design | Cross-sectional survey |
| Sampling method | Non-probability online sampling |

## Analytical Framework

The complete analytical workflow includes:

### 1. Data Preprocessing

- Participant eligibility screening
- Missing-value assessment
- Data-quality auditing
- Variable standardization
- Categorical and ordinal encoding
- Multiple-response processing
- Potential duplicate-response screening

### 2. Descriptive Statistical Analysis

- Sociodemographic characteristics
- Social media usage patterns
- Fast-food content-viewing frequency
- Self-reported consumption behaviors
- Perceived social media influence
- Publication-quality data visualization

### 3. Bivariate Association Analysis

- Pearson's chi-square tests
- Monte Carlo conditional tests
- Cramér's V effect sizes
- Spearman's rank correlations
- Bootstrap 95% confidence intervals
- Benjamini–Hochberg false discovery rate correction

### 4. Multivariable Regression Analysis

- Multicollinearity assessment using variance inflation factors
- Proportional-odds ordinal logistic regression
- Global and predictor-specific proportional-odds assumption tests
- Threshold-specific cumulative logistic regression
- Binary logistic regression
- Robust confidence interval estimation
- Holm multiple-comparison correction
- Model-standardized probabilities

### 5. Sensitivity Analysis

- Alternative predictor coding
- Potential duplicate-response exclusions
- Nonstandard response exclusions
- Alternative uncertain-response classifications
- Nonlinear age adjustment
- Categorical content-viewing frequency analysis

### 6. Exploratory Machine Learning

- Dummy Classifier
- Logistic Regression
- Random Forest
- Repeated stratified group cross-validation
- ROC-AUC and average precision evaluation
- Held-out permutation importance
- Feature ablation analysis
- Predictive performance comparison

### 7. Reproducibility Assessment

- Regression model convergence checks
- Analytical sample verification
- Cross-validation integrity assessment
- Software version documentation
- Aggregate result consolidation

## Analytical Sample Sizes

| Analytical Component | Participants |
|---|---:|
| Adult descriptive sample | 390 |
| Primary adjusted weekly consumption model | 389 |
| Primary adjusted purchase or consumption model | 349 |
| Primary adjusted perceived influence model | 389 |
| Exploratory machine-learning analysis | 347 |

Sample sizes differ because model-specific complete-case analysis was performed and uncertain purchase or consumption responses were excluded from the principal binary analysis.

## Exploratory Machine-Learning Performance

| Model | ROC-AUC (Mean ± SD) | Average Precision | Balanced Accuracy | Brier Score |
|---|---:|---:|---:|---:|
| Dummy Classifier | 0.500 ± 0.000 | 0.622 | 0.500 | 0.237 |
| Logistic Regression | 0.757 ± 0.056 | 0.820 | 0.669 | 0.194 |
| Random Forest | 0.750 ± 0.048 | 0.829 | 0.647 | 0.198 |

Predictive performance was evaluated using 10 repetitions of five-fold stratified group cross-validation.

These findings represent exploratory internal predictive performance rather than causal explanation or externally validated prediction.

## Software and Dependencies

The analytical workflow was developed using Python in Google Colaboratory.

The principal libraries are:

- NumPy
- Pandas
- SciPy
- Statsmodels
- Scikit-learn
- Matplotlib
- Jupyter Notebook

Install the required dependencies using:

```bash
pip install numpy pandas scipy statsmodels scikit-learn matplotlib jupyter
```

The exact software versions used for the analysis are recorded in the following file inside the aggregate results archive:

```text
Documentation/Analysis_Metadata.json
```

## How to Reproduce the Analysis

1. Download or clone this repository.
2. Open `Fast_Food.ipynb` using Google Colab or Jupyter Notebook.
3. Install the required Python libraries.
4. If authorized to access the adult-only analytical dataset, update the CSV input path in the data-loading cell.
5. Execute the notebook cells sequentially.
6. Compare the generated aggregate analytical results with the archived tables and figures.

The notebook expects the original questionnaire-column structure.

The complete historical eligibility audit cannot be independently reproduced from the public files because the original survey export is not distributed. When using an authorized adult-only dataset, distinguish historical recruitment counts from the counts in the supplied analytical file.

## Generated Analytical Outputs

The aggregate results archive contains the following directories:

```text
Submission_Package/
│
├── Main_Tables/
├── Supplementary_Tables/
├── Main_Figures/
├── Supplementary_Figures/
└── Documentation/
```

The analytical outputs include:

- Descriptive statistical tables
- Bivariate association results
- Regression coefficients and odds ratios
- 95% confidence intervals
- Proportional-odds assumption tests
- Sensitivity analysis results
- Machine-learning performance metrics
- Permutation importance results
- Feature ablation results
- Publication-quality SVG figures
- Reproducibility audit logs
- Analysis metadata

The supplementary directory labels reflect the original computational export structure; final manuscript tables and figures are numbered separately.

## Data Availability

The analytical code and aggregate research outputs are provided to support methodological transparency and reproducibility.

The participant-level survey dataset is not publicly available due to ethical and privacy considerations.

Requests for access to the adult-only analytical dataset may be considered by the corresponding author, subject to appropriate ethical approval, institutional restrictions, and data-protection requirements.

Individual survey responses, timestamps, personal comments, and participant-level model predictions are excluded from the public release package.

## Ethical Considerations

The original study protocol was reviewed by the Ethical Review Committee of Skill Morph Research Lab, Bangladesh.

**Ethical approval reference:**

`SkillMorph/ES/2025/03(01)`

All respondents younger than 18 years were excluded from the revised analytical sample.

Public release of the research artifacts remains subject to file verification and the documented ethics committee determination concerning the original recruitment and consent deviation and the proposed adult-only reanalysis.

## Research Team

| Author | Affiliation |
|---|---|
| Farhana Yasmin | Dhaka International University; Skill Morph Research Lab |
| Md. Sazzad Hossain | Dhaka International University |
| Tanjila Shabnam | Dhaka International University; Skill Morph Research Lab |
| Md. Touhiduzzaman | Dhaka International University; Skill Morph Research Lab |
| Md. Alamgir Hossain | State University of Bangladesh; Skill Morph Research Lab |

### Corresponding Author

**Md. Alamgir Hossain**

Department of Computer Science and Engineering  
State University of Bangladesh  
Dhaka, Bangladesh

**ORCID:** [0000-0001-5120-2911](https://orcid.org/0000-0001-5120-2911)

## Citation

If you use the analytical code or aggregate research outputs, please cite the associated research article and specify the repository URL, release version, and commit hash.

Publication details and the article DOI will be added upon publication.

## Declaration of Generative AI Use

ChatGPT (OpenAI) was used to assist with statistical analysis code development, methodological refinement, interpretation of analytical outputs, manuscript drafting, and language editing.

The authors executed the analytical workflow and retain full responsibility for verifying the analytical results, scientific accuracy, interpretation, and research integrity.

## License

Reuse of the analysis code and aggregate research outputs is subject to the license files provided by the authors.

No license or permission to access, reproduce, or redistribute the underlying participant-level dataset is granted through this repository.

## Acknowledgments

The authors acknowledge the study participants and Skill Morph Research Lab, Bangladesh, for research support.

---

**Research Areas:** Public Health | Social Media | Fast Food | Statistical Analysis | Machine Learning | Reproducible Research
