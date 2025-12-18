# California Child Care Data Analysis

This project contains data and analysis tools for California child care from the RR Network (1996-2023).

## Data Files

- **14 CSV files** covering years: 1996, 1998, 2000, 2002, 2004, 2006, 2008, 2010, 2012, 2014, 2017, 2019, 2021, 2023
- **52,038 total records** across California and 58 counties
- **6 main categories**:
  1. Licensed Child Care Supply (16,520 records)
  2. Income & Poverty (14,041 records)
  3. People (9,912 records)
  4. Child Care Request Data (7,435 records)
  5. Cost of Care (3,304 records)
  6. Labor Force (826 records)

## Analysis Scripts

### Quick Start (No Dependencies)

```bash
python3 analyze_simple.py
```

This runs a comprehensive analysis with no visualization libraries needed. It will generate:
- Data summary
- Cost trends analysis
- Supply trends analysis
- Supply vs demand analysis
- County comparisons

### Full Analysis (With Visualizations)

First, install dependencies:

```bash
# Option 1: Using pip with virtual environment (recommended)
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Option 2: System packages (on Debian/Ubuntu)
sudo apt install python3-pandas python3-matplotlib python3-seaborn python3-numpy

# Option 3: Using pipx (for isolated installations)
pipx install --system-site-packages pandas matplotlib seaborn numpy
```

Then run the full analysis:

```bash
python3 analyze_childcare_data.py
```

This will generate PNG charts:
- `cost_comparison.png` - Infant vs preschool costs over time
- `supply_trends.png` - Licensed facilities and spaces trends
- `county_comparison_facilities.png` - Top counties by facilities
- `population_trends.png` - Population trends

## Key Insights from 2023 Data

### Costs (California Statewide)
- **Infant care (centers)**: $19,718.92/year (181% increase since 1996)
- **Preschool care (centers)**: $11,699.48/year (139% increase since 1996)
- **Family child care homes** are typically 25% cheaper for infant care

### Supply
- **Total facilities**: 35,836 (down from peak of 50,290 in 2008)
  - Child care centers: 10,552 (29%)
  - Family child care homes: 25,284 (71%)
- **Total licensed spaces**: 990,332 (29% increase since 1996)
  - Infant spaces: 54,433
  - Preschool spaces: 539,912
  - School age spaces: 124,470

### Supply vs Demand Gap
- **2.6 million children** aged 0-5 in California
- **594,345 licensed spaces** for ages 0-5
- **Ratio**: 0.23 spaces per child (4.4 children per space)

Note: This shows licensed capacity, not actual enrollment or availability.

## Custom Analysis Examples

### Using Python

```python
from analyze_simple import ChildCareDataAnalyzer

# Initialize
analyzer = ChildCareDataAnalyzer(".")

# Get time series for a specific metric
data = analyzer.get_time_series(
    data_field='Total facilities',
    geography='Los Angeles',
    category_1='Licensed Child Care Supply'
)
print(data)

# Compare counties
analyzer.compare_counties(
    'Total facilities',
    year=2023,
    top_n=10,
    category_1='Licensed Child Care Supply'
)

# Export filtered data
analyzer.export_filtered_data(
    'la_cost_data.csv',
    category_1='Cost of Care',
    geography='Los Angeles'
)

# Supply vs demand for specific county
analyzer.supply_vs_demand('San Diego', 2023)

# See all available metrics
analyzer.get_available_metrics()

# Or filter by category
analyzer.get_available_metrics(category_1='Income & Poverty')
```

## Data Categories and Metrics

### Licensed Child Care Supply
- Total facilities, centers, family child care homes
- Licensed spaces by age group (infant, preschool, school age)
- Child Care Food Program participation
- Public contracts
- Schedule offerings (full-time, part-time, nontraditional hours)

### Cost of Care
- Annual full-time costs for infant care (0-23 months)
- Annual full-time costs for preschool care (2-5 years)
- By provider type (centers vs family child care homes)

### Child Care Request Data
- Requests by age group
- Requests for full-time care by age
- Requests for nontraditional hours

### People
- Total population
- Number of children by age (0-12)
- Language spoken at home
- Race/ethnicity demographics

### Income & Poverty
- Median household income
- Poverty rates
- Income as percentage of state median

### Labor Force
- Labor force participation
- Employment statistics
- Commute times

## Data Source

California Child Care Resource and Referral Network
https://rrnetwork.org/research/child-care-data-tool

Date retrieved: 2024-12-18

## Notes

- Some years have missing data points (NaN values)
- Data collection was biennial but skipped some years
- Values with commas/dollar signs are automatically cleaned for numeric analysis
- Zone.Identifier files are Windows download metadata and can be ignored
