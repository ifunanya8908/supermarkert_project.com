# Supermarket Sales Data Analysis Project

## 1. Project Overview
This project analyses supermarket sales data to understand business performance, customer behaviour, product performance, and profitability.

The goal is to transform raw data into meaningful insights that can help management make informed business decisions. All 24 business questions were solved in **Excel** and then in **MySQL**, and the results were cross-checked against each other.

## 2. Dataset
- **Dataset:** Supermarket Large Dataset
- **Source:** Kaggle
- **Link:** https://www.kaggle.com/datasets/thanhbinh2412/supermarket-large-dataset
- **Size:** 120,000 transactions, 75,799 customers, 5,000 products, 45 categories, 33 columns
- **Period:** January 2023 to December 2024

## 3. Project Objectives
- Analyse supermarket sales performance.
- Identify top-selling products.
- Understand customer purchasing behaviour.
- Evaluate product profitability.
- Identify sales trends.
- Provide recommendations to improve business performance.

## 4. Tools Used
| Tool | Purpose |
|---|---|
| Microsoft Excel | Pivot tables, formulas, and the first pass at all 24 questions |
| MySQL Workbench | SQL queries to answer and verify the questions |
| GitHub | Version control and portfolio |
| Power BI | Dashboard (next stage) |

## 5. Project Methodology
1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (Excel)
5. SQL Analysis (MySQL)
6. Data Visualization (Power BI, next stage)
7. Insights and Recommendations

### SQL Data Preparation
1. Imported the CSV into a MySQL schema named `supermarket`.
2. Renamed the table to `supermarket_project` (the import created a name with a space).
3. Created a backup table (`supermarket_backup`) before making changes.
4. Converted number columns (`unit_price`, `net_sales`, `gross_profit`, `quantity`, and others) from text to `DECIMAL` and `INT` so sums and averages work correctly.
5. Checked that totals matched before and after the conversion.

## 6. Key Performance Indicators (KPIs)
| KPI | Result |
|---|---|
| Total Revenue | 10,454,215.92 |
| Total Profit | 3,770,441.83 (about 36.1% margin) |
| Total Transactions | 120,000 |
| Average Sale | 87.12 |
| Total Customers | 75,799 (about 1.6 purchases each) |
| Highest Sales Month | July 2023 (454,292.49) |
| Lowest Sales Month | September 2024 (414,026.42) |
| Top Category (sales and profit) | Grocery (530,894.15 sales, 185,877.89 profit) |

## 7. Business Questions and Answers at a Glance

### Sales Analysis
| # | Question | Answer |
|---|---|---|
| 1 | Total revenue | 10,454,215.92 |
| 2 | Total transactions | 120,000 |
| 3 | Average sales value | 87.12 |
| 4 | Highest sales month | July 2023 (454,292.49) |
| 5 | Lowest sales month | September 2024 (414,026.42) |
| 6 | Sales trend | Steady: about 5.22M in 2023 and 5.23M in 2024, with no real growth |

### Product Analysis
| # | Question | Answer |
|---|---|---|
| 7 | Highest revenue products | Product_3015 (26,182.43), Product_2410, Product_3712 |
| 8 | Lowest revenue products | Product_706 (71.08), Product_4325, Product_257 |
| 9 | Top categories by sales | Grocery (530,894.15), Meat, Fruits |
| 10 | Top categories by profit | Grocery (185,877.89), Meat, Vegetables |
| 11 | Poorly performing products | 10 products lose money, led by Product_3149 (-1,426.83 profit) |

### Customer Analysis
| # | Question | Answer |
|---|---|---|
| 12 | Unique customers | 75,799 |
| 13 | Top customers | C00052072 (4,608.64 spent, from a single purchase) |
| 14 | Top customer groups | Regular Shopper (2,083,196.61), Family Shopper, Budget Shopper |
| 15 | Purchasing patterns | Sales are spread evenly across the week (Monday highest, Saturday lowest); In Store is about 59.8% of sales |

### Profitability Analysis
| # | Question | Answer |
|---|---|---|
| 16 | Total profit | 3,770,441.83 |
| 17 | Highest profit products | Product_3712 (14,722.44), Product_1599, Product_983 |
| 18 | Lowest profit products | Product_3149 (-1,426.83), Product_4978, Product_3387 |
| 19 | Categories with negative profit | None. Every category is profitable |
| 20 | Factors behind low profit | Heavy discounts: loss-making sales average 41.07% discount against 10.89% for profitable sales |

## 8. Key Insights

1. **Total profit is 3,770,441.83** on net sales of 10,454,215.92, an overall margin of about 36%.

2. **Heavy discounting is the main cause of low profit.** Profit margin falls from 44% at no discount to 23% at 30% off, 8% at 40% off and **-6% at 50% off**. Sales at 40–50% off are about 10% of all transactions but only 0.3% of profit.

3. **Discounts do not make customers buy more.** Customers buy about 8.8 items per sale at every discount level (8.84 at 0% and 8.78 at 50%), so a bigger discount only lowers the price.

4. **No category loses money, but 318 products do.** All 45 categories are profitable (lowest: Pens at 28,249.76), while 318 of 5,000 products lose a combined 59,471.23. These products account for 7,651 loss-making sales (about 6.4% of all sales), and every sale of these products makes a loss. The 10 worst products were sold at 40–50% discount on average and lost about 11,557 together.

5. **Sales are flat and mostly in-store.** 2023 and 2024 sales are almost identical (about 5.2 million each). In Store is 59.8% of sales, and the Mobile App (15%), Website (10.3%), Click and Collect (8%) and Home Delivery (6.9%) bring the other 40%.

6. **Most customers buy only once.** 58% of customers bought just once, yet repeat customers bring 63% of sales. The loyalty program makes almost no difference: members return at 42.1% against 41.7% for non-members, and members spend about the same per sale (87.24 against 86.84).

7. **Revenue is spread widely.** The top 10 customers make up only about 0.35% of revenue, and the top 3 products about 0.7%, so the supermarket does not depend on a few big buyers or products.

## 9. Recommendations (Questions 21 to 24)

**Increase sales**
- Grow the Mobile App and delivery channels.
- Run campaigns in the weakest months (February and September) and on Saturdays.
- Grow the basket with bundles and "buy more, save more" offers instead of deep price cuts.
- Offer non-members rewards to join. They bring about 30% of sales.

**Improve profitability**
- Cap discounts at about 30%.
- Review the 318 loss-making products one by one (price, supplier cost or discount), or drop them.
- Lower costs in low-margin departments and promote high-margin ones.

**Products and categories needing attention**
- The 318 loss-making products, and the worst 10 in particular.
- Low-profit and low-margin categories, and categories with many loss-making sales.

**Customer retention**
- Focus on winning a second purchase, since 58% of customers buy only once.
- Make the loyalty program reward repeat buying, with benefits that grow with each tier.
- Look after the top 10% of customers, who bring 36% of sales.
- Reward with value (points, bundles, free delivery) and not with deep discounts.

## 10. Excel and SQL Cross-Check

Both tools were used on the same data, and the results agree.

| Finding | Excel | SQL |
|---|---|---|
| Channel shares (In Store, Mobile App, Website, Click and Collect, Home Delivery) | 59.8%, 15%, 10.3%, 8%, 6.9% | 59.8%, 15.0%, 10.3%, 8.0%, 6.9% |
| Items per sale across discount levels | about 8.8 | 8.74 to 8.98 |
| Share of sales from non-members | about 30% | 29.9% |
| Loss-making sales | 6.4% of sales | 7,651 of 120,000 |
| Loss from loss-making sales (and from the 318 products) | 59,471.23 | 59,471.23 |

*Note:* the Excel pivots add each calendar month across both years (February and September are weakest), while the SQL month queries look at one month in one year (July 2023 highest, September 2024 lowest). These are two views of the same data, not a disagreement.

## 11. Expected Deliverables
- Cleaned Dataset
- Excel Analysis (`supermarket_analysis.xlsx`)
- SQL Queries (`supermarket_analysis.sql`)
- Power BI Dashboard (next stage)
- Business Insights
- Final Recommendations

## 12. Screenshots

<img width="756" height="376" alt="image" src="https://github.com/user-attachments/assets/847e957b-95b2-4eb1-87b0-241f06970cb9" />
<img width="451" height="396" alt="image" src="https://github.com/user-attachments/assets/9957543e-2bab-4a5c-8936-dc27dbeec599" />
<img width="436" height="413" alt="image" src="https://github.com/user-attachments/assets/c1c5120e-812e-4d0a-880b-593410b5debf" />

## 13. Conclusion
This project demonstrates how data analysis can help businesses understand their performance, identify challenges, and make better business decisions.

---

**Author:** Ifunanya Onyekwelu

**Role:** Junior Data Analyst
**Project:** Supermarket Sales Data Analysis
