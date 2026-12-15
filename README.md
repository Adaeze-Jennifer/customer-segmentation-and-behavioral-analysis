# Customer Segmentation and Behavioral Analysis | Power BI📊 
A Power BI analysis of 500 customers by demographics, region, occupation, income and tenure, built to show who the customers are, where growth is slowing and which segments to target.

![Dashboard](images/customer_segmentation_dashboard.png)

## 📌Highlights
- **Customer profile:** average age **46.28,** average tenure **4.96 years,** average income **$114,400,** a mature and established base.
- **Growth has stalled:** customer acquisition peaked around **2019-2020,** then fell for five years in a row through 2025.
- **Private segment is small everywhere:** Retail is 57.2% of customers, Corporate 33.8% and Private only **9%,** with the same pattern in every region.
- **West trails the other regions** (South leads, then East and North), while the segment mix stays the same, so the gap is in acquisition volume, not customer type.
- **Engineers are the largest customer group**, but **Traders earn the most** on average, so income alone does not explain who becomes a customer.

## 🛠Tools
- ```Power BI``` (Power Query, DAX, data visualisation)
- ```Excel``` (initial data inspection)

## ❓Business Problem
A customer base can look stable while growth quietly stalls. This project profiles the customers and answers three questions for the business:
* Who are our customers, and which segments make up the base?
* Where is growth coming from, and where is it slowing?
* Which segments and regions should marketing target or fix first?

## 🔍Project scope & methodology
|         **Step**        |                                                                            **Details**                                                                           |
|:------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Business&nbsp;case**     | Understand the customer base well enough to target marketing, improve retention and restart customer growth.                                                     |
| **Stakeholders**        | **Marketing** (segment targeting and campaigns), **Sales / Acquisition** (regional growth), and **Product / Strategy** (offer design for underrepresented segments).         |
| **Measurement&nbsp;plan**| Track total customers, average age, average tenure and average income, plus customer counts by join year, region, segment, gender, age group and occupation.     |
| **Data&nbsp;preparation**    | In Power Query: removed duplicates, handled missing or inconsistent values, corrected data types and renamed and reordered columns.                              |
| **Feature&nbsp;engineering** | Created three columns: `Year` (from join date), `Tenure` (years as a customer) and `Age Group` (Youth, Young Adult, Adult, Senior).                                    |
| **Data&nbsp;structure**    | One row per customer covering demographic, geographic, professional and financial fields.                                                                        |
|**Analysis&nbsp;&amp;&nbsp;Visuals**  | Four DAX measures (Total Customers, Average Age, Average Tenure, Average Income), seven visuals, and slicers for Region, Gender, Customer Segment and Age Group. |

## 📚Dataset Description
* **Source:** Customer Segmentation Dataset, 500 customer records with join dates from 2015 to 2025. Add the source link here.
* **Fields:** `CustomerID`, `Name, Gender`, `Age`, `Region`, `Occupation`, `Income`, `Customer_Segment` and `Join_Date`, plus the three columns created above.

## Business Questions Answered
- How has customer growth changed over time?
- Which region has the most customers?
- What are the main customer segments?
- How are customers split by gender and age group?
- What are the average income and tenure?
- Which occupations make up most of the base, and how does income compare across them?

## 📈Key Analytical Findings
|S/N|         **Area**         |                                          **Result**                                          |
|:-:|:-------------------------|:---------------------------------------------------------------------------------------------|
| 1 | **Customer profile**     | Average age 46.28, tenure 4.96 years, income $114,400                                        |
| 2 | **Gender**               | Balanced: 51.2% male, 48.8% female                                                           |
| 3 | **Segments**             | Retail 57.2%, Corporate 33.8%, Private 9%                                                    |
| 4 | **Growth trend**         | Acquisition peaked around 2019-2020, then declined every year to 2025                        |
| 5 | **Regions**              | South leads, then East and North. West is lowest, with the same segment mix as the others    |
| 6 | **Age**                  | Adults and Young Adults make up most customers                                               |
| 7 | **Occupation vs income** | Engineers are the largest group. Traders have the highest average income but fewer customers |

## 📊Insights & Business Implications
* **The decline is structural.** One weak year could be an outside shock, but five consecutive years of falling acquisition, while average tenure stays near five years, points to an acquisition problem, not a retention problem.
* **West's gap is about volume.** Because the segment mix is the same across regions, the region is not attracting a different kind of customer. It is attracting fewer.
* **Income does not drive who joins.** Traders earn the most but are outnumbered by Engineers, which suggests occupation and product relevance matter more than purchasing power.

## 💡Recommendations
1. **Run a diagnostic on declining acquisition** by region, occupation and segment to find where new customers stopped arriving.
2. **Review the Private segment strategy:** decide whether to grow it or deprioritize it, since it stays near 9% everywhere.
3. **Retain Engineers** with loyalty and engagement programs, as they are the largest group.
4. **Investigate why Traders are underrepresented** despite higher income (product fit and acquisition channels).
5. **Lift West region acquisition,** where the gap is volume, not market fit.
6. **Test premium offerings,** given the $114,400 average income, particularly for underrepresented segments.

## Limitations
>[!Note]
> The dataset has 500 customers and no purchase or activity data, so "engagement" here means customer count, not usage.
>
> If 2025 is a partial year, the latest drop in acquisition may be overstated.
>
> Findings describe patterns in the data, not causes.

## 📊Dashboard Features
- KPI cards for the four DAX measures
- Customer growth timeline, customers by region, gender, segment and occupation, and age-group visuals
- An extra income-by-occupation chart that goes beyond the project brief
- Slicers for Region, Gender, Customer Segment and Age Group, powering an interactive dashboard

## 📂Repository Structure

```text
├── images/
│   └── customer_segmentation_dashboard.png   # Power BI dashboard screenshot
├── project files/
│   ├── customer_segmentation.pbix          # Interactive Power BI report file
│   └── customer_segmentation_dataset.xlsx  # Cleaned source dataset
└── README.md                               # Project documentation and insights
```

## 📒Project files
|S/N|               **File**              |                                   **Description**                                  |
|:-:|:------------------------------------|:-----------------------------------------------------------------------------------|
| 1 | [**customer_segmentation_dashboard.png**](https://github.com/Adaeze-Jennifer/Customer_Segmentation_and_Behavioural_Analysis_Power_BI/blob/main/images/dashboard_screenshot.png) | Screenshot of the final Power BI Dashboard                                         |
| 2 | [**customer_segmentation.pbix**](https://github.com/Adaeze-Jennifer/Customer_Segmentation_and_Behavioural_Analysis_Power_BI/blob/main/project%20files/customer_segmentation.pbix)         | Power BI file with data model, DAX measures and visuals (open in Power BI Desktop) |
| 3 |[**customer_segmentation_dataset.xlsx**](https://github.com/Adaeze-Jennifer/customer-segmentation-and-behavioral-analysis/blob/main/project%20files/customer_dataset.xlsx)               | Cleaned dataset used for segmentation analysis                                     |
| 4 |[**README.md**](https://github.com/Adaeze-Jennifer/customer-segmentation-and-behavioral-analysis/blob/main/README.md) | Executive summary, methodology, key findings, business implications, and recommendations. |

### 👤 Contact & Connection
> **Name** Adaeze Jennifer Onuigbo
> 
> **Role** Data Analyst & Business Intelligence Analyst
> 
> **Connect** [Email](mailto:adaezeonuigbo15@gmail.com) | [LinkedIn](https://www.linkedin.com/in/adaezeonuigbo) | [GitHub](https://github.com/Adaeze-Jennifer) |


[↑ Back to Top](#top)
  

