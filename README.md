# HR Analytics Dashboard (Power BI)

An interactive Power BI dashboard that explores employee attrition across 1,470 employee records.

![Dashboard overview](Screenshots/01_overview.png)

## Headline numbers

| Total employees | Attrition | Attrition rate | Active employees | Average age |
|---|---|---|---|---|
| 1,470 | 237 | 16.12% | 1,233 | 37 |

*Attrition rate = employees who left ÷ total employees.*

## Key insights

- **Young employees leave most often.** The under-25 group has 39.2% attrition. The 35–54 groups are near 10%.
- **Sales has the highest department rate** at 20.6%, followed by HR at 19.0% and R&D at 13.8%.
- **R&D has the largest number of leavers** (133 of 237), mainly because it is the biggest department.
- **Life Sciences (89) and Medical (63)** account for the most leavers by education field.
- **Job satisfaction matters.** Attrition is 22.8% at rating 1 and 11.3% at rating 4.

### Further findings from the dataset (not shown on the dashboard)

- Employees working overtime have 30.5% attrition, compared with 10.4% for others.
- Sales Representatives have the highest rate of any job role (39.8%).

These are patterns in the data and do not prove what causes attrition.

## Suggested actions

- Review onboarding and career support for employees under 25.
- Look into workload and overtime.
- Find out why Sales Representatives leave, for example through exit interviews.

## Interactivity

The education slicer and chart selections filter the dashboard.

| Bachelor’s Degree selected | Sales selected |
|---|---|
| ![Bachelor's filter](Screenshots/02_bachelors_filter.png) | ![Sales filter](Screenshots/03_sales_filter.png) |

## Files

- `Dashboard/` : Power BI file (.pbix)
- `Dataset/` : Excel data
- `Screenshots/` : dashboard images

## Tools

Microsoft Power BI and Microsoft Excel
