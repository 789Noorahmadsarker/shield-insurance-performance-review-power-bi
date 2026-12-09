# My Work and Solution

[← Back to project introduction](README.md) · [← Problem statement](PROBLEM_STATEMENT.md)

---

## Summary

I delivered a Power BI report that meets **all 17 client requirements**: a home page and three report pages, with consistent filters, a clear visual design based on the Shield logo, and plain-language summaries on every page.

**Tools:** Power BI Desktop · Power Query · DAX · Data Modeling · Smart Narrative

**🔗 Live dashboard:** [Open the interactive report](https://shorturl.at/PG8mW)

---

## 1. Data Preparation and Model

- Brought **five related tables** together and cleaned them so every field was typed and consistent.
- Organised them as a **star schema**: premiums and settlements as the main facts, with customer, policy and date as supporting tables.
- Used a proper **181-day date table**, so all monthly and daily analysis is reliable.
- Built the business calculations (growth, share of total, expected settlement) so every number responds to the filters.

## 2. Design and Navigation

- A dark, modern design with a **colour theme taken from the Shield Insurance logo**.
- **Consistent colour coding:** each sales mode and age group keeps the same colour on every page.
- A **home page** with buttons to each report page, and a Home button on every page.
- **Synced filters** that stay in place as the user moves between pages.
- A **plain-language page summary** on each page that updates with the filters, so a manager can read the story in seconds.

---

## 3. The Report Pages

### Page 1: General View
The headline view of the business.
- Total customers and revenue, with change versus last month
- Daily revenue and customer growth
- Revenue and customers by city
- Customers by age group
- Monthly trend with a one-click switch between revenue and customers

### Page 2: Sales Mode Analysis
How each sales channel performs.
- Customer share and revenue share by sales mode
- Ranked comparison of the four modes
- Monthly trend of each mode, including its share of the mix

### Page 3: Age Group Analysis
What each age group buys and is expected to claim.
- Customers by six age bands, plus a count of customers without an age group so totals always reconcile
- Expected settlement by age group
- Preferred sales mode by age group
- Preferred policy by age group

---

## 4. How Each Requirement Was Met

| Feature | Page | Delivered by |
|---|---|---|
| F1 Total customers and revenue | 1 | KPI cards |
| F2 Month-over-month change | 1 | "Last month" comparison on the cards |
| F3 Age group segmentation | 1, 3 | Age group chart and matrix |
| F4 Revenue by city and age group | 1 | City bar chart and matrix |
| F5 Customers by city and age group | 1 | City tooltip and matrix |
| F6, F7 Daily revenue and customer growth | 1 | KPI cards |
| F8 Revenue / customers switch | 1 | Monthly trend with a tile switch |
| F9 Filters | 1, 2, 3 | Filter strip, synced across pages |
| F10 Sales mode page | 2 | Dedicated page |
| F11, F12 Customer and revenue split | 2 | Donut charts and ranked bars |
| F13 Sales mode trend by month | 2 | Line chart and 100% stacked column |
| F14 Age group page | 3 | Dedicated page |
| F15 Expected settlement | 3 | Expected settlement bar chart |
| F16 Age group vs sales mode | 3 | Sales mode preference chart |
| F17 Age group vs policy preference | 3 | Policy preference chart |

**Result: 17 of 17 features delivered.**

---

## 5. Quality Checks

I tested the report to make sure the numbers can be trusted:

- Total customers: **26,841**; total revenue: about **₹98.9 Cr**
- The four sales modes add up to 100%
- Age groups plus customers without an age group add up to exactly 26,841
- The matrix total matches the city chart
- Every page summary stays true under any filter selection
- The same colour is used for the same category on every page

---

## 6. Key Findings

- **Offline-Agent** is the largest sales channel, with about **55.4%** of customers.
- **March 2023** had **7,081** policies, almost double a typical month (about 3,800 to 4,100 policies in the other months).

| Month | Policies |
|---|---|
| Nov 2022 | 3,787 |
| Dec 2022 | 4,020 |
| Jan 2023 | 3,919 |
| Feb 2023 | 3,885 |
| **Mar 2023** | **7,081** |
| Apr 2023 | 4,149 |

---

## 7. Points to Confirm with the Client

Rather than guess, I listed the open questions that could change the numbers:

1. Should age be counted at the purchase date or the period end?
2. Is expected settlement premium × settlement %, or a percentage of coverage?
3. What caused the March 2023 spike: a campaign or a year-end effect?
4. How should customers under 18 be shown?
5. Are charts acceptable for the city and age splits, or should tables stay as an alternative view?

---

## What This Project Shows

- Turning a business brief into a clear set of deliverables and **covering every requirement**
- Building a **clean data model** and reliable calculations
- **Data storytelling** for non-technical users, with summaries that stay accurate under any filter
- A careful approach to **quality checks** and to raising open questions

[← Back to project introduction](README.md)
