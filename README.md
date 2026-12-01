# Major-Capstone-of-Data-Analytics-using-Python
final project of data analytics for manager using python. 
Customer Personality Analysis
Understanding Purchase Behaviour and Marketing Campaign Effectiveness
Course: Data Analytics for manager using Python (DAM)
Programme: PGDM
Domain: Marketing / Customer Analytics
Dataset: Customer Personality Analysis (Kaggle)
Primary tools: Python, Pandas, NumPy, Matplotlib, Seaborn,
Statsmodels and Scikit-learn
Notebook:
Marketing_Campaign_Analysis_Colab_No_SQL_Separate_Cells.ipynb
1. Project Overview
This project analyses customer demographics, purchasing behaviour and
responses to marketing campaigns. The purpose is to turn customer-level
data into practical insights that can support customer segmentation,
offer design and more efficient marketing decisions.

The analysis focuses on understanding how customer characteristics and
purchasing patterns are associated with:
- Total customer spending.
- Product-category spending.
- Purchase-channel behaviour.
- Acceptance of the latest marketing campaign.
- Differences between customer groups.
The project is designed as a managerial decision-support exercise. The
emphasis is on a clearly framed business problem, justified data
preparation, appropriate analysis, verified findings and realistic
recommendations---not on using the most complex model.
2. Business Context and Problem Statement
Marketing teams often need to decide which customers to prioritise, what
types of offers may be relevant to different customer groups, and how to
use campaign budgets efficiently. Treating every customer in the same
way may lead to inefficient targeting.

Business problem: The marketing team needs to understand how
customer demographics and purchasing behaviour relate to customer
spending and marketing campaign acceptance, so that customer targeting
and offer decisions can be better informed.

Main analytical question:
How do customer demographics, purchasing behaviour and previous
campaign responses relate to customer spending and acceptance of
marketing campaigns?

This is an analytical study of relationships in the available dataset.
It does not establish that any variable causes higher spending or
campaign acceptance.
3. Project Objectives
1. Profile customers: Describe the customer base using available
   demographic, household and enrolment information.
2. Understand purchase behaviour: Examine spending across product
   categories and the use of different purchasing channels.
3. Compare customer groups: Identify differences in spending and
   campaign response across relevant customer categories.
4. Study relationships: Examine associations between customer
   characteristics, purchasing behaviour and total spending using
   descriptive statistics and correlation.
5. Model spending patterns: Use an appropriate regression model to
   examine variables associated with total product spending.
6. Explore behaviour dimensions: Use Principal Component Analysis
   (PCA) on selected product-spending variables to explore whether
   several measures can be represented by fewer dimensions.
7. Translate results into decisions: Develop evidence-based
   recommendations for customer targeting, campaign planning and
   marketing resource allocation.
4. Industry Engagement and Evidence Required
The DAP capstone brief requires the business problem to be anchored in
direct engagement with an industry professional. The team should retain
evidence of outreach and interaction, such as:
- Initial LinkedIn message, email or meeting request.
- Reply or confirmation of discussion.
- Notes from the discussion and the finalised business problem.
- Formal request for relevant, anonymised data.
- If a public dataset is used, a message showing that the industry
  professional reviewed it and considered it a reasonable proxy for
  the business problem.
Important project documentation note: The use of a public Kaggle
dataset does not itself prove industry validation. Add the actual
outreach, data-request and dataset-vetting evidence to the project
appendix or supporting folder. Do not state that a professional approved
the dataset unless that confirmation has genuinely been received.

If proprietary customer data is unavailable, document the request and
the reason it could not be shared. The capstone brief allows a suitable
public or secondary dataset to be used, provided the request and
dataset-vetting process are documented.
5. Dataset Description and Source
Dataset name: Customer Personality Analysis
Source: Kaggle
Dataset page:
https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis\
Local filename: marketing_campaign.csv

The dataset contains customer-level information, including:
- Customer ID.
- Year of birth and education.
- Marital status and household composition.
- Income.
- Customer enrolment date and recency.
- Spending across product categories.
- Purchases through different channels.
- Website visits.
- Previous campaign acceptance indicators.
- Complaints and response to the latest campaign.
Dataset suitability
The file inspected for this project contains 2,240 records and 29
original columns. It provides multiple numeric variables suitable for
descriptive statistics, group comparisons, correlation, regression and
PCA. It also contains data-quality issues that can be identified and
documented during cleaning.

The dataset is a single customer-level table. The current Python
notebook analyses it as one table. The professor's overall capstone
guidance also expects related tables, or a single table that can
sensibly be split into related tables, so that SQL queries and joins are
meaningful. Any proposed table design and SQL work must be documented
separately if required for the complete capstone.
Dataset limitations
- The data is a public secondary dataset, not the team's
  organisation's internal customer database.
- The dataset may not represent the current customer base, campaign
  practices or market conditions of a particular company.
- The available fields do not necessarily capture every factor that
  influences spending or campaign response.
- Results should be treated as indicative patterns in this dataset,
  not as guaranteed outcomes for another business.
- The dataset's source, licence and permitted academic use should be
  checked before final submission.
6. Data Quality Review and Cleaning Approach
The notebook performs initial inspection and applies documented cleaning
rules. The cleaning decisions should be reviewed against the actual
output generated when the notebook is run.
Initial data checks
The analysis checks:
- Dataset dimensions and column names.
- Data types and basic structure.
- Missing values.
- Exact duplicate records.
- Constant or non-informative columns.
- Unusual values and potential outliers.
- The meaning and suitability of variables selected for analysis.
Cleaning decisions
  Data issue              Treatment / approach    Reason
  Missing values in       Median imputation, with The median is less
Income                a missing-value         affected by extreme
indicator retained      values than the mean;
the indicator preserves
information that the
original value was
missing

  Exact duplicate rows    Check and report;       Duplicate records can
remove only if          distort counts and
duplicates are present  summaries
and removal is
justified               

  Potential outliers      Detect using box plots  Unusually high spending
and the IQR method;     may represent genuine
flag and investigate    high-value customers

  Constant columns such   Exclude from analytical Constant variables do
as Z_CostContact and  modelling where they    not help explain
Z_Revenue             contain no variation    differences between
customers

  Age derived from birth  Treat as age relative   The dataset is
year                    to the dataset's        historical; calculating
historical reference    current age would be
period, not as current  misleading
age                     
Unusual age values      Flag and investigate;   Values may require
do not silently delete  contextual judgement
before exclusion
Outlier policy: IQR flags are not automatic deletion instructions.
High-value customers may be genuine and commercially important. Any
removal, capping or retention decision must be explained in the cleaning
log.

The notebook should be run from top to bottom. Record the actual number
of missing values, duplicates, flagged outliers and rows retained after
cleaning in the final report.
7. Data Dictionary
A data dictionary should identify each variable used in the analysis,
its meaning, type or unit, and any relevant limitation. The notebook
includes a data dictionary section for the dataset.

Key variable groups include:
  Variable group          Examples                 Analytical purpose
  Customer identifier     ID                     Record identification;
not a behavioural
measure

  Demographics            Year_Birth,            Customer profile
Education,             comparisons
Marital_Status         

  Household               Kidhome, Teenhome    Household composition

  Customer relationship   Dt_Customer, Recency Enrolment timing and
days since last
purchase

  Income                  Income                 Customer economic
profile

  Product spending        MntWines, MntFruits, Product-category and
MntMeatProducts,       total spending
MntFishProducts,
MntSweetProducts,
MntGoldProds           

  Purchase channels       NumWebPurchases,       Channel and
NumCatalogPurchases,   deal-purchase behaviour
NumStorePurchases,
NumDealsPurchases      

  Digital engagement      NumWebVisitsMonth      Website visit frequency

  Campaign history        AcceptedCmp1 to        Previous campaign
AcceptedCmp5           acceptance indicators

  Latest campaign outcome Response               Acceptance of the
latest campaign
Customer service        Complain               Complaint indicator
The data dictionary should be checked against the original dataset
documentation. Do not assume units or definitions that are not supported
by the source.
8. Analytical Methodology
The project follows the staged DAP workflow and uses techniques covered
in the course.
8.1 Data loading and inspection
- Load the dataset into Python.
- Inspect its shape, columns, data types and sample records.
- Review missing values and duplicates.
- Confirm that the file is read correctly. The supplied file has a
  .csv extension but is tab-separated, so the correct delimiter must
  be used when importing it.
8.2 Data cleaning and feature preparation
- Treat missing income values using the documented median-imputation
  approach.
- Create a missing-income indicator.
- Check and document duplicate records.
- Identify constant columns and exclude them from analysis where
  appropriate.
- Create total product spending by adding the six product-category
  spending variables.
- Create derived variables only where their definition is clear and
  explainable.
- Identify outliers with the IQR method and retain or treat them only
  with a documented reason.
8.3 Exploratory Data Analysis (EDA)
EDA is used to understand the distribution and quality of the data
before modelling. It includes:
- Customer profile summaries.
- Spending summaries.
- Purchase-channel summaries.
- Campaign-response counts and rates.
- Group-wise summaries using groupby and pivot tables.
- Comparison of relevant customer groups.
8.4 Descriptive statistics
The analysis uses appropriate descriptive measures, including:
- Count.
- Mean.
- Median.
- Variance.
- Standard deviation.
- Minimum and maximum.
- Quartiles.
Mean and median should be interpreted together, particularly where
spending is skewed or influenced by a small number of high-spending
customers.
8.5 Visualisation
Matplotlib and Seaborn are used to create charts that answer specific
business questions. Depending on the variable and question, the notebook
includes or may include:
- Histograms for distributions.
- Box plots for spread and potential outliers.
- Bar charts for customer groups and campaign outcomes.
- Scatter plots for relationships between numeric variables.
- A correlation heat map.
Each chart should have a clear title, labelled axes and a short
interpretation explaining the managerial meaning. A chart should not be
included only for decoration.
8.6 Correlation analysis
A correlation matrix and heat map are used to identify the direction and
strength of linear relationships among selected numeric variables.

Correlation is used to shortlist relationships for further
investigation. It does not establish causation. The interpretation
should also consider whether two variables may be related to a third
factor.
8.7 Regression analysis
The notebook uses an Ordinary Least Squares (OLS) regression model with
total product spending as the continuous dependent variable.

The purpose is to examine how selected customer and purchasing variables
are statistically associated with spending, while holding the other
included variables constant.

The model should be evaluated using the actual output, including:
- Coefficients and their direction.
- P-values and statistical significance, where appropriate.
- R-squared and adjusted R-squared.
- Overall model output.
- Practical meaning and limitations of the selected predictors.
Regression coefficients show associations within this dataset. They
should not be described as proof that a factor causes spending to
increase or decrease.

The latest campaign Response variable is binary. The notebook
therefore examines campaign acceptance through counts, proportions and
group comparisons rather than treating ordinary OLS as the main
binary-outcome model.
8.8 Principal Component Analysis (PCA)
PCA is applied to selected product-spending variables to explore whether
correlated spending measures can be summarised into a smaller number of
components.

The analysis uses standardisation before PCA because the variables may
have different spreads. Interpretation should consider:
- Explained variance by each component.
- Cumulative explained variance.
- Component loadings.
- Which product categories contribute most to each component.
A component should be given a business-friendly label only after
examining its loadings. Do not assign a label based on assumption alone.
9. Analysis Plan: Objective, Technique and Decision Use
  Objective               Technique               Decision the analysis
may inform
  Profile customers       Descriptive statistics  Which customer groups
and group-wise          should be understood
summaries               separately?

  Understand spending     Product-category        Which categories
patterns                summaries and           contribute most to
visualisations          customer spending?

  Compare purchasing      Grouping, pivot tables  How do spending and
behaviour               and charts              channel patterns differ
across customer groups?

  Examine campaign        Response counts, rates  Which observed customer
acceptance              and group comparisons   groups show higher or
lower acceptance in
this dataset?

  Examine factors         Correlation and OLS     Which variables are
associated with         regression              most strongly
spending                                        associated with total
spending?

  Reduce spending         Standardised PCA        Can product-category
dimensions                                      spending be summarised
into fewer
interpretable
dimensions?
Support marketing       Synthesis of findings   What targeting,
decisions                                       offer-design or
budget-allocation
actions are reasonable
to test?
10. Managerial Interpretation and Recommendations
Recommendations must be written only after the notebook has been run and
the actual outputs have been reviewed. Each recommendation should be
linked to a finding and should state what a marketing manager could do
with that finding.

Potential decision areas include:
- Customer targeting: Use observed spending and purchase behaviour
  to identify customer groups that may warrant different communication
  or offer strategies.
- Offer design: Compare deal-oriented purchasing with overall
  spending before deciding which groups may respond to promotional
  offers.
- Channel planning: Review web, catalogue and store purchasing
  patterns when planning channel-specific communication.
- Campaign evaluation: Compare acceptance rates across relevant
  customer groups rather than relying only on the total number of
  acceptances.
- Customer retention: Examine recency and spending patterns to
  identify groups that may merit further engagement.
- Budget allocation: Prioritise experiments or campaigns based on
  evidence from the customer groups and behaviours observed.
These are areas for managerial consideration, not conclusions in advance
of the analysis. Any proposed action should be proportionate to the
strength and limitations of the evidence. Where possible, test
recommendations through a controlled campaign before wider
implementation.
11. Key Findings
Insert the final findings here after running the notebook. Use the
actual generated outputs; do not copy example values or assumptions
without checking them.

For each finding, record:
1. The question being answered.
2. The statistic, chart or model output supporting it.
3. What the result means in business terms.
4. What the result does not establish.
5. The possible managerial action.
Suggested findings to report:
- Customer profile and income distribution.
- Average and median total product spending.
- Spending contribution by product category.
- Purchase-channel patterns.
- Latest campaign acceptance rate.
- Differences in spending or response across customer groups.
- Strongest relevant correlations.
- Regression model fit and the most meaningful coefficients.
- PCA explained variance and interpretation of components.
12. Project Deliverables and Capstone Stage Alignment
The professor's DAP capstone has five analytical checkpoints followed by
the final presentation, defence and peer review.
  Stage                          Timing                Marks What must be covered
  Stage 1:                 By Session 5                    3 Contact an industry
Industry                                                   professional, identify a real
Outreach &                                                 managerial problem, explain why
Working Problem                                            analytics is relevant and
retain outreach evidence

  Stage 2:                 By Session 8                    6 Final problem statement,
Problem,                                                   measurable objectives, formal
Objectives,                                                data request, named dataset,
Dataset &                                                  industry interaction evidence
Analysis Plan                                              and technique-to-decision
analysis plan

  Stage 3: Data           By Session 11                    5 Load data, data dictionary,
Cleaning,                                                  dataset vetting evidence,
Summary                                                    missing values, duplicates,
Statistics & EDA                                           inconsistent entries, IQR
outlier checks, cleaning log,
summary statistics and
group-wise observations

  Stage 4:                By Session 14                    5 Purposeful Matplotlib/Seaborn
Visualisation,                                             charts,
Descriptive                                                mean/median/variance/standard
Statistics &                                               deviation/quartiles,
Correlation                                                correlation matrix and heat
map, interpretations and
shortlist of relationships

  Stage 5:         Submit by Session 18                    6 Regression and/or PCA with
Regression/PCA                                             justification, SQL queries and
with SQL                                                   joins that feed the Python
Integration                                                analysis, verification of
outputs, draft decision-support
report and AI-use note

  Final                 Sessions 19--20                   20 Business context, validated
Presentation &                                             problem, data preparation and
Defence                                                    limitations, key findings,
recommendations, ethics,
practical considerations and
defence of choices
Individual Peer       Sessions 19--20                    5 Individual contribution,
Review                                                     effort, collaboration,
ownership and participation in
questioning
Current notebook scope
This notebook covers the Python analysis: data loading, cleaning, data
dictionary, EDA, summary statistics, visualisation, correlation, OLS
regression and PCA.

SQL is intentionally not included in this notebook. The professor's
overall Stage 5 requirement includes SQL integration. If this notebook
is used as part of the full capstone submission, the team must
separately prepare the required SQL database/table design, queries,
joins and output summaries, and show how those outputs feed the Python
analysis. The team should also confirm with faculty how the Python-only
notebook is to be submitted alongside the SQL component.
13. Final Report Structure
The final report should read like a decision-support document for a
marketing manager. A suitable structure is:
1. Executive summary for decision-makers.
2. Marketing context and business problem.
3. Problem statement and project objectives.
4. Industry engagement and data request summary.
5. Dataset source, description, suitability and limitations.
6. Data dictionary and data preparation.
7. Cleaning log and justification of decisions.
8. Analytical approach in accessible business language.
9. Key findings from EDA, descriptive statistics and visualisation.
10. Correlation, regression and PCA results.
11. Customer behaviour implications and possible segments.
12. Recommendations for offer design, targeting and budget allocation.
13. Limitations, ethical considerations and next steps.
14. AI-use disclosure.
15. Appendix containing code, SQL files and supporting evidence.
14. Limitations and Ethical Considerations
- The analysis uses public secondary data and may not reflect a
  specific organisation's actual customers.
- Historical customer information should not be presented as current
  without verification.
- Missing-value imputation can affect statistical summaries and model
  results; the missingness indicator helps preserve transparency.
- Outliers may represent genuine high-value customers and should not
  be removed automatically.
- Correlation and OLS regression do not establish causality.
- PCA components are mathematical summaries and require careful
  interpretation before being given business labels.
- Campaign response patterns in this dataset do not guarantee that a
  future campaign will produce the same results.
- Customer-level data should be handled responsibly. Do not attempt to
  identify individuals or combine the dataset with identifying
  information.
- Recommendations should be tested and reviewed before being used for
  real campaign decisions.
