# Iowa Liquor Sales Analysis

A comprehensive data analysis project examining liquor purchase patterns in Iowa, analyzing 3 million transactions from the Iowa Department of Revenue's Alcoholic Beverages Division dataset.

## Overview

This project analyzes liquor purchasing behavior by Iowa retailers holding Class "E" liquor licenses (grocery stores, liquor stores, and convenience stores) from January 2012 to April 2025. The analysis provides insights into product performance, seasonal trends, and geographic patterns in Iowa's liquor market.

## Dataset

- **Source**: Iowa Department of Revenue, Alcoholic Beverages Division
- **Size**: 13.1 million total rows (3 million used in analysis)
- **Time Period**: January 1, 2012 - April 1, 2025
- **Granularity**: Individual purchase transactions

Each row represents a single liquor purchase transaction including product details, vendor information, store location, and financial metrics.

## Key Features

### Data Wrangling
- Processed 3 million transaction records
- Handled missing values across multiple columns
- Validated data types and removed duplicates
- Derived profit metrics for financial analysis

### Dimensional Modeling
Implemented a star schema with the following dimensions:
- **Orders**: Transaction-level purchase details
- **Date**: Temporal analysis dimensions
- **Store**: Retail location information
- **Vendor**: Supplier and manufacturer details

### Analysis & Insights

**Insight 1: Top Product Performance**
- Identified top 2 most purchased products: Black Velvet and Tito's Handmade Vodka
- Black Velvet shows higher purchase frequency, especially in Q1
- Tito's demonstrates significantly higher average profit per transaction

**Insight 2: Category Analysis**
- Canadian Whiskeys generate higher profit margins compared to American Vodkas
- Top three cities by sales volume show consistent preference patterns
- Category-level analysis reveals optimization opportunities for inventory management

## Technologies Used

- **Python**: Primary programming language
- **Jupyter Notebook**: Interactive analysis environment
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib/Seaborn**: Data visualization
- **SQL**: Database queries and dimensional modeling

## Project Structure

```
.
├── Group4_notebook.ipynb       # Main analysis notebook
├── Group4_Presentation.pptx    # Project presentation
└── README.md                   # Project documentation
```

## Key Findings & Recommendations

1. **Product Promotion Strategy**: The Iowa State Government should promote Tito's Handmade Vodka through advertising and bundling strategies to boost sales while maintaining higher profit margins.

2. **Inventory Optimization**: Focus on maintaining adequate stock levels of Canadian Whiskeys in high-volume cities to maximize profit potential.

3. **Bulk Purchase Incentives**: Implement incentive programs for stores in top-performing cities to buy in bulk, reducing transportation costs and improving supply chain efficiency.

4. **Seasonal Stocking**: Adjust inventory levels for Black Velvet in Q1 to meet seasonal demand patterns.

## Analysis Components

### Ask 1: Dataset Understanding & Initial Exploration
- Comprehensive dataset overview
- Data ownership and governance
- Business value and use cases

### Ask 2: Data Wrangling & Dimensional Model Design
- Data cleaning and validation
- Star schema implementation
- Dimension table creation

### Ask 3: Data Analysis & Visualization
- Exploratory data analysis
- Statistical analysis
- Interactive visualizations

## Contributors

- Jonathan Beck
- Henrique Cassol
- Matthew Wolf
- Beibarys Nyussupov

## License

This project uses public data from the Iowa Department of Revenue.
