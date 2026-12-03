# PhonePe Payment Insights Dashboard (Power BI)

An interactive Power BI dashboard that analyses **300,000 UPI-style payment transactions** from **~108K users** to track transaction volume, value, success rate, service mix, and user demographics.

![Dashboard preview](images/Dashboard.png)
![Service tooltip](images/Tooltip-1.png)
![Age segment tooltip](images/Tooltip-2.png)


## Business Questions Answered
- How are transaction volume and value trending month over month?
- Which services (Loans, Insurance, Money Transfer, Recharge) drive the most value?
- Which age segments contribute the most to usage?
- How reliable are payments (success vs failed vs pending)?
- Is usage different on weekdays vs weekends?

## Key Metrics (full dataset)
| Metric | Value |
|---|---|
| Total Transactions | 300K |
| Total Transaction Value | ₹3.47bn |
| Users | ~108K |
| Success Rate | 96.00% |

## Key Insights
- **Loans dominate value:** about ₹2.5bn of the ₹3.47bn total (~72%), well ahead of Insurance (₹0.5bn), Money Transfer (₹0.4bn) and Recharge (₹0.1bn).
- **Gen X (37.4%) and Millennials (37.3%)** make up roughly three quarters of the segment contribution; Gen Z is 20.7% and Boomers 4.6%.
- **Weekday vs weekend:** weekdays account for 71.6% of transactions, which is close to their 5/7 share of the calendar, so per-day activity is roughly flat across the week.
- **Payments are reliable:** 96% success rate across the dataset. <!-- add your finding on failure reasons here -->

## Data Model
Star schema with two fact/dimension tables and a custom date table.

| Table | Rows | Columns |
|---|---|---|
| `All_Transactions` | 300,000 | Transaction_ID, Amount, User_ID, Service, Service Type, Payment_Status, Reason, Date |
| `All_Users` | 107,658 | User_ID, Name, Age, Join_Date, Age Segment |
| `Date_Table` | calculated | Date, Year, Month, Month No., Quarter, Weekday, Day No., Weekend |

Relationships: `All_Users[User_ID]` → `All_Transactions[User_ID]` (one-to-many), `Date_Table[Date]` → `All_Transactions[Date]` (one-to-many).

> Dataset note: <!-- state the source, e.g. Kaggle link. User names look synthetic, so say so here. -->

## DAX Measures
```dax
Total Transactions = COUNTROWS(All_Transactions)

Total Transaction Value = SUM(All_Transactions[Amount])

Total Users = DISTINCTCOUNT(All_Users[User_ID])

Successful Transactions =
CALCULATE([Total Transactions], All_Transactions[Payment_Status] = "Successful")

Success Rate = DIVIDE([Successful Transactions], [Total Transactions])

Total Trans PrevMonth =
CALCULATE([Total Transactions], DATEADD(Date_Table[Date], -1, MONTH))

Total Trans MOM % =
DIVIDE([Total Transactions] - [Total Trans PrevMonth], [Total Trans PrevMonth])

Trans Value PrevMonth =
CALCULATE([Total Transaction Value], DATEADD(Date_Table[Date], -1, MONTH))

Trans Value MOM % =
DIVIDE([Total Transaction Value] - [Trans Value PrevMonth], [Trans Value PrevMonth])
```

Date table:
```dax
Date_Table =
ADDCOLUMNS(
    CALENDAR(MIN(All_Transactions[Date]), MAX(All_Transactions[Date])),
    "Year", YEAR([Date]),
    "Month", FORMAT([Date], "MMM"),
    "Month No.", MONTH([Date]),
    "Quarter", "Q" & FORMAT([Date], "Q"),
    "Weekday", FORMAT([Date], "dddd"),
    "Day No.", WEEKDAY([Date], 2),
    "Weekend", IF(WEEKDAY([Date], 2) >= 6, "Weekend", "Weekday")
)
```

## Dashboard Features
- KPI cards: transactions, value, users, success rate, with month-over-month growth
- Slicers for Month and Payment Status (Failed / Pending / Successful)
- Transactions over time (volume and value)
- Age segment contribution with drill-through tooltip
- Service-wise transaction value with tooltip breakdown by service type
- Top 5 users by transaction value
- Weekday vs weekend usage

## Tools
Power BI Desktop, DAX, Power Query, data modelling (star schema)

## How to Use
1. Download `PhonePe_Dashboard.pbix`
2. Open in Power BI Desktop
3. Use the Month and Payment Status slicers, and hover over visuals for tooltips

## Author
**Ashraful Ejaz Ahmad**
[LinkedIn](https://linkedin.com/in/ashraful-ahmad-5797742b5) | [GitHub](https://github.com/ashraful-ahmad)
