# AI-Powered Sales Performance Analysis and Customer Segmentation for a Paint and Chemical Supply Company

**University of Petra, Graduation Project 307498, Business Intelligence and Data Analytics**

This project studies two years of real sales data from a paint and chemical supply company. It looks for the reason behind the drop in sales in 2025, divides the customers into groups with Machine Learning, and shows the results in three Power BI dashboards.

![Sales Overview dashboard](images/dashboard_1_sales_overview.png)

## Main Results

| Result | Value |
|---|---:|
| Net sales in 2024 | 516,359.50 |
| Net sales in 2025 | 328,812.48 |
| Change | -36.32% |
| Part of the drop that comes from one customer | 87.84% |
| Change without this customer | -6.49% |
| Customer segments | 4 |
| Silhouette score of the final model | 0.4531 |

---

## [**Title Page & Authors**](docs/documentation.md#title-page--authors)

- **Author:** Malak Almousa, 202411478
- **Supervised by:** [Supervisor Name]
- **Course:** 307498 – Graduation Project
- **Semester:** First Semester, 2026/2027
- **Date:** December 2026

## Table of Content

The full documentation is in [docs/documentation.md](docs/documentation.md).

- [Abstract](docs/documentation.md#abstract)
- [Acknowledgment](docs/documentation.md#acknowledgment)
- [Business Intelligence Project Description and Objectives](docs/documentation.md#business-intelligence-project-description-and-objectives)
- [Data Research and Acquiring Effort](docs/documentation.md#data-research-and-acquiring-effort)
- [Data Description and Understanding](docs/documentation.md#data-description-and-understanding)
- [Data Primary Cleaning and Transformation](docs/documentation.md#data-primary-cleaning-and-transformation)
- [Data Visualization and Insights](docs/documentation.md#data-visualization-and-insights)
- [Dashboard Design & Business Insights](docs/documentation.md#dashboard-design--business-insights)
- [Advanced Analytics and AI Modeling](docs/documentation.md#advanced-analytics-and-ai-modeling)
- [Tools Research and Selection Effort](docs/documentation.md#tools-research-and-selection-effort)
- [Project Deployment Effort – Use Case](docs/documentation.md#project-deployment-effort--use-case)
- [Results](docs/documentation.md#results)
- [References](docs/documentation.md#references)

---

## [**Abstract**](docs/documentation.md#abstract)

Companies that sell paints and chemicals depend on customers who buy again and again, so losing one of them can change the result of a whole year. This project studies the sales of a UAE-based paint and chemical supply company using real data from its factory in Jordan. The data covers 2024 and 2025, and the project looks for the reasons behind the drop in sales and divides the customers into clear groups.

The work started with 2,161 sales and return records. Python and Google Colab were used to check and clean the data, analyze the sales and test the results. Each customer was then described by recency, frequency and monetary value (RFM), and the customers were grouped with K-Means and Hierarchical Clustering. The final tables were connected in Power BI, where three dashboards were built for sales, customers, and products and returns.

Net sales decreased by 36.32% in 2025, but one large customer who stopped buying explains 87.84% of this drop. Without this customer the decrease is only 6.49%, although the last quarter of 2025 stays weak. Both models gave the same four customer segments, with a silhouette score of 0.4531. The company can use these results to follow up its important customers and to watch its sales every month.

## [**Acknowledgment**](docs/documentation.md#acknowledgment)

I would like to thank my supervisor, [Supervisor Name], the teachers of the Business Intelligence and Data Analytics department at the University of Petra, and the company that shared its sales data.

## [**Business Intelligence Project Description and Objectives**](docs/documentation.md#business-intelligence-project-description-and-objectives)

The company sells paints, detergent materials, plastic materials and other chemicals to a small number of traders and factories. It records every sale, but the records alone do not show who is buying less or which products are losing sales.

The project answers three questions:

1. Where did the drop in sales come from?
2. Who are the customers, and which of them stopped buying?
3. What should the company do first?

## [**Data Research and Acquiring Effort**](docs/documentation.md#data-research-and-acquiring-effort)

The data was obtained from the company as one Excel file. It covers 24 months, from January 2024 to December 2025. The company name is hidden and the customers are shown only as codes.

- Raw data: [data/raw](data/raw)
- Data prepared for Power BI: [data/processed](data/processed)

## [**Data Description and Understanding**](docs/documentation.md#data-description-and-understanding)

The file has 2,161 sales and return lines, 21 columns, 44 customers and 251 items in 61 categories. The data dictionary and the quality check are in the documentation. One important test showed that quantity × price × (1 - discount) gives the recorded amount in all the rows, so the sales values can be trusted.

## [**Data Primary Cleaning and Transformation**](docs/documentation.md#data-primary-cleaning-and-transformation)

| Problem | What was done |
|---|---|
| 960 empty cells, most of them in Color | 813 colors named "Not Applicable", and the rest of the cells named "Unknown" |
| Same name written in different ways | The text was made the same |
| One line with quantity and price switched | The line and its return were marked |
| 149 repeated rows | Marked and tested later, not deleted |
| No full date | A monthly date was created |

No row was deleted, and net sales stayed 845,171.98 before and after the cleaning.

## [**Data Visualization and Insights**](docs/documentation.md#data-visualization-and-insights)

![Monthly net sales](images/figure_03_month.png)

The two years are close in the first half of the year and move apart after July. The largest customer bought 164,732.19 in 2024 and nothing in 2025. Without this customer, the first three quarters of 2025 are better than 2024, but the fourth quarter stays weak.

## [**Dashboard Design & Business Insights**](docs/documentation.md#dashboard-design--business-insights)

**1. Sales Overview:** When did the sales of 2025 fall behind, and in which customer type? The image is at the top of this page. The gap started in August, and detergents customers lost the most.

**2. Customers:** Which customers and segments changed, and who should be contacted first?

![Customers dashboard](images/dashboard_2_customers.png)

**3. Products and Returns:** Did the drop come from the products, the prices or the returns? The prices of the main categories did not fall in general, so the drop comes from quantities more than prices.

![Products and Returns dashboard](images/dashboard_3_products_returns.png)

## [**Advanced Analytics and AI Modeling**](docs/documentation.md#advanced-analytics-and-ai-modeling)

Each customer was described by recency, frequency and monetary value (RFM). K-Means and Hierarchical Clustering were compared, and both placed all 44 customers in the same groups. K-Means with four clusters was selected as the final model.

| Segment | Customers | Share of sales |
|---|---:|---:|
| High-Value Active | 11 | 52.49% |
| Active Low-Frequency | 16 | 17.35% |
| Lapsed Mid/High-Value | 6 | 26.58% |
| Inactive Low-Value | 11 | 3.58% |

## [**Tools Research and Selection Effort**](docs/documentation.md#tools-research-and-selection-effort)

- **Python in Google Colab:** Pandas, NumPy, Matplotlib, Seaborn, SciPy and Scikit-learn for cleaning, analysis, tests and modeling
- **Power BI Desktop:** data model, DAX measures and dashboards
- **Microsoft Excel:** the original data and the file moved to Power BI

## [**Project Deployment Effort – Use Case**](docs/documentation.md#project-deployment-effort--use-case)

The managers use the project as an interactive Power BI report. The Sales Overview page is for the general manager, the Customers page helps the sales manager choose who to contact, and the Products and Returns page is for reviewing items and prices. The report was not published online because the data is private.

## [**Results**](docs/documentation.md#results)

The total shows a drop of 36.32%, but most of it is the loss of one large customer. The second problem is a weak fourth quarter, when fewer customers were buying.

**Recommendations:**

- Contact the Lapsed customers, starting with CUST0103401.
- Keep regular contact with the High-Value Active customers.
- Offer related products to the Active Low-Frequency customers.
- Review what happened from October to December 2025.
- Add an invoice number and the full date to the sales records.

**Limits:** the data covers only two years and 44 customers, and it shows what changed but not why.

## [**References**](docs/documentation.md#references)

The references are listed in the documentation.

---

## Repository Structure

```
├── README.md
├── requirements.txt
├── docs/
│   ├── documentation.md                          Full documentation
│   └── Sales_Project_Presentation_Paint.pptx     Discussion slides
├── data/
│   ├── raw/Sales Data (002) 2.xlsx               Original data
│   └── processed/Graduation_Project_PowerBI.xlsx Clean data and segments
├── notebooks/GP_14_dec_updated.ipynb             Cleaning, analysis and models
├── dashboards/Sales_Dashboards.pbix              Power BI report
├── models/model.txt                              Settings of the final model
└── images/                                       Charts and dashboards
```

## Code Setup and Running

**The notebook (Google Colab)**

1. Open [Google Colab](https://colab.research.google.com) and upload `notebooks/GP_14_dec_updated.ipynb`.
2. Choose **Runtime**, then **Run all**.
3. When the upload button appears, choose `Sales Data (002) 2.xlsx` from `data/raw`.
4. At the end, the notebook downloads the Excel file used by Power BI.

The libraries are listed in `requirements.txt` and are already available in Colab. To run the notebook on a computer instead, install them with `pip install -r requirements.txt`, put the Excel file beside the notebook, and skip the cells that use `google.colab`.

**The dashboards (Power BI Desktop)**

1. Open `dashboards/Sales_Dashboards.pbix`.
2. To refresh the data, change the source path to `Graduation_Project_PowerBI.xlsx` on your computer, then press **Refresh**.
