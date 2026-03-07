---
type: Template
domain: Data & Analysis
pattern: New dataset, data quality assessment, understanding data
framework: Exploratory Data Analysis (EDA)
tags: #template #data #analysis
---

# Exploratory Data Analysis Template

## When to Use This Template

- ✅ Working with new/unfamiliar dataset
- ✅ Need to understand data before modeling
- ✅ Data quality assessment
- ✅ Finding patterns, anomalies, relationships
- ✅ Generating hypotheses for deeper analysis

## Prerequisites

- Access to dataset (CSV, database, API, etc.)
- Tools for analysis (Python/pandas, R, SQL, spreadsheet)
- Understanding of data source and context

---

## Template

### Step 1: Dataset Overview

**Goal**: Understand basic characteristics of the data

**Fill in**:

- **Data Source**: [Where does this data come from?]
  -

- **Time Period**: [What dates/period does data cover?]
  -

- **Number of Records**: [Row count]
  -

- **Number of Features**: [Column count]
  -

- **Update Frequency**: [Real-time / Daily / Weekly / Static]
  -

- **Primary Key**: [What uniquely identifies each record?]
  -

---

### Step 2: Feature Inventory

**Goal**: Catalog all variables and their types

**Fill in**:

| Feature Name | Data Type | Description | Example Values |
|--------------|-----------|-------------|----------------|
| [column1] | [numeric/categorical/datetime/text] | [what it represents] | [sample values] |
| [column2] | | | |
| [column3] | | | |

**Feature Categories**:
- **Numeric** (continuous): [list]
- **Numeric** (discrete/count): [list]
- **Categorical**: [list]
- **Datetime**: [list]
- **Text**: [list]
- **Boolean**: [list]

---

### Step 3: Data Quality Assessment

**Goal**: Identify data issues and gaps

#### Missing Data
**Fill in**:

| Feature | Missing Count | Missing % | Pattern? |
|---------|---------------|-----------|----------|
| [column] | [count] | [%] | [MCAR/MAR/MNAR] |
| | | | |

**Missing Data Patterns**:
- MCAR (Missing Completely At Random): No pattern
- MAR (Missing At Random): Missing relates to other variables
- MNAR (Missing Not At Random): Missingness is systematic

**Action Plan for Missing Data**:
- [ ] Drop rows (if <5% missing randomly)
- [ ] Impute (mean, median, mode, or model-based)
- [ ] Keep as separate category (if missingness is informative)
- [ ] Investigate pattern (if MNAR)

---

#### Duplicates
- **Duplicate Records**: [Count]
- **Are duplicates valid or errors?** [Valid / Errors]
- **Action**: [Keep / Remove / Investigate]

---

#### Outliers & Anomalies
**Check each numeric feature for outliers**:

| Feature | Min | Max | Potential Outliers | Valid or Error? |
|---------|-----|-----|--------------------|-----------------|
| [column] | | | [values] | [Valid/Error] |
| | | | | |

**Notes on Outliers**:
-

---

#### Data Type Issues
- [ ] Numeric stored as text
- [ ] Dates in multiple formats
- [ ] Categorical with too many categories (high cardinality)
- [ ] Text fields that should be categorical

**Issues Found**:
-

---

### Step 4: Univariate Analysis

**Goal**: Understand distribution of each variable individually

#### Numeric Features

**For each numeric feature**:

**Feature**: [name]
- **Mean**: ___
- **Median**: ___
- **Std Dev**: ___
- **Min**: ___
- **Max**: ___
- **Distribution Shape**: [Normal / Skewed / Bimodal / Uniform]
- **Visualization**: Histogram, box plot
- **Insights**:
  -

(Repeat for each numeric feature)

---

#### Categorical Features

**For each categorical feature**:

**Feature**: [name]
- **Unique Values**: [count]
- **Top 5 Categories**:
  1. [category]: [count] ([%])
  2.
  3.
  4.
  5.
- **Distribution**: [Balanced / Imbalanced]
- **Visualization**: Bar chart, pie chart
- **Insights**:
  -

(Repeat for each categorical feature)

---

### Step 5: Bivariate Analysis

**Goal**: Understand relationships between variables

#### Numeric vs Numeric (Correlation)

**Correlation Matrix** (pairwise correlations):

| Feature A | Feature B | Correlation | Strength | Relationship |
|-----------|-----------|-------------|----------|--------------|
| [col1] | [col2] | [0.85] | [Strong] | [Positive/Negative] |
| | | | | |

**Correlation Strength**:
- 0.0-0.3: Weak
- 0.3-0.7: Moderate
- 0.7-1.0: Strong

**Key Relationships Found**:
-

**Visualization**: Scatter plots, correlation heatmap

---

#### Categorical vs Numeric (Group Comparisons)

**For each categorical-numeric pair**:

**Categorical**: [name]
**Numeric**: [name]

| Category | Mean | Median | Distribution |
|----------|------|--------|--------------|
| [cat1] | | | |
| [cat2] | | | |

**Insights** (e.g., "Category A has 2x higher values than B"):
-

**Visualization**: Box plots by group, violin plots

---

#### Categorical vs Categorical (Contingency Tables)

**For each categorical-categorical pair**:

**Feature A**: [name]
**Feature B**: [name]

**Cross-tab**:
|  | Cat B1 | Cat B2 | Cat B3 |
|--|--------|--------|--------|
| **Cat A1** | [count] | | |
| **Cat A2** | | | |

**Insights** (associations, dependencies):
-

**Visualization**: Stacked bar charts, heatmaps

---

### Step 6: Temporal Analysis (if time-series)

**Goal**: Understand patterns over time

**If data has datetime**:

- **Trend**: [Increasing / Decreasing / Stable / Seasonal]
  -

- **Seasonality**: [Daily / Weekly / Monthly / Yearly patterns?]
  -

- **Outlier Events**: [Spikes or drops on specific dates]
  -

- **Gaps**: [Missing time periods?]
  -

**Visualization**: Line plots, decomposition plots

---

### Step 7: Segmentation & Patterns

**Goal**: Identify natural groupings or segments

**Segments Discovered**:

1. **Segment**: [Description]
   - **Size**: [% of data]
   - **Characteristics**: [Defining features]
   - **Behavior**: [How different from others]

2. **Segment**:
   - **Size**:
   - **Characteristics**:
   - **Behavior**:

**Visualization**: Cluster plots, segment profiles

---

### Step 8: Key Insights Summary

**Goal**: Synthesize findings into actionable insights

**Top 5 Insights**:
1.
2.
3.
4.
5.

**Surprises** (unexpected findings):
-

**Data Quality Issues** (must address):
-

**Hypotheses for Further Investigation**:
1.
2.
3.

---

### Step 9: Next Steps

**Goal**: Define follow-up actions

**Based on EDA, what should happen next?**

- [ ] Clean data (handle missing, outliers, duplicates)
- [ ] Feature engineering (create new variables)
- [ ] Deep-dive analysis on [specific finding]
- [ ] Statistical testing (confirm relationships)
- [ ] Modeling / prediction
- [ ] Share findings with stakeholders

**Priority Next Steps**:
1.
2.
3.

---

## Success Criteria

- [ ] Dataset characteristics understood (size, features, types)
- [ ] Data quality issues identified
- [ ] Distributions of key variables visualized
- [ ] Relationships between variables explored
- [ ] Key insights documented
- [ ] Hypotheses generated for deeper analysis
- [ ] Next steps defined

---

## Common Pitfalls

- 🔴 **Jumping to modeling**: Skipping EDA and going straight to ML
- 🔴 **Not visualizing**: Relying only on summary statistics
- 🔴 **Ignoring data quality**: Not checking for missing, outliers, errors
- 🔴 **Confirmation bias**: Only looking for expected patterns
- 🔴 **Not documenting**: Losing insights and having to redo analysis
- 🔴 **Over-interpreting**: Seeing patterns in noise (need statistical tests)

---

## Worked Example

**Dataset**: E-commerce transactions (10,000 records, 8 features)

### Overview:
- 10,000 transactions from Jan-Dec 2023
- Features: user_id, date, category, amount, payment_method, location, device, returned

### Data Quality:
- Missing: 2% of payment_method (MCAR), drop rows
- Outliers: 5 transactions >$10,000 (valid, corporate orders)
- Duplicates: None

### Univariate:
- Amount: Mean $85, Median $60, right-skewed (most transactions small, few large)
- Category: Electronics (40%), Apparel (30%), Home (20%), Other (10%)
- Returned: 12% of transactions

### Bivariate:
- Correlation: Amount and return rate (r=0.45) - higher amount → more returns
- Category vs Amount: Electronics highest ($120 avg), Apparel lowest ($50 avg)
- Device vs Return: Mobile users return 18% vs Desktop 8%

### Key Insights:
1. Mobile users have 2x return rate (UX issue?)
2. High-value items (>$200) have 30% return rate
3. Returns spike in January (post-holiday)
4. Payment method doesn't affect return rate

### Next Steps:
1. Investigate mobile UX (high return rate)
2. Build return prediction model (focus on amount + device)
3. A/B test improved mobile checkout flow

---

## Related

- **Frameworks**: Statistical Testing, Data Visualization, Feature Engineering
- **IMs**: [[Data Quality Patterns]], [[Analysis Methods]]
- **Other Templates**: [[A/B Test Design]], [[Research Investigation]]

---

*Remember: EDA is about understanding data, not proving hypotheses. Stay curious, visualize liberally, and let the data tell its story.*
