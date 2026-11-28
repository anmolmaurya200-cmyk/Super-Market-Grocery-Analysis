# Supermart Grocery Sales Dashboard

**Student:** Anmol Kumar | **Tool used:** [Excel / Power BI / Tableau]

## 1. Project overview

Supermart is a grocery retailer in Tamil Nadu. Its raw order data is too large to read line by line, so I built a one-page dashboard for a non-technical manager. It shows how sales and profit have grown, which categories and sub-categories earn the most, how discounts affect profit, and where the orders come from.

## 2. Dataset

- 9,994 orders and 11 columns, from 2015 to 2018
- 7 categories, 23 sub-categories, 24 cities, 5 regions, and 50 customer names
- Fields: Order ID, Customer Name, Category, Sub Category, City, Order Date, Region, Sales, Discount, Profit, State
- All orders are in one state, Tamil Nadu

## 3. Data preparation

- **Checks done:** No missing values and no duplicate rows. Order ID is unique for every row.
- **Date handling:** Order Date comes in two formats in the source file (for example 11-08-2017 and 4/15/2018). Because of that, I analysed sales by year only, and the year is the same in both formats. I did not analyse months.
- **Fields I created:** [for example Year, Discount Band]
- **Discount bands:** 10-15%, 16-20%, 21-25%, 26-30% and 31-35%, to compare margin across discount levels.
- The original CSV is kept unedited in the repo.

## 4. KPI definitions

- **Total Sales** = sum of Sales
- **Total Profit** = sum of Profit
- **Profit Margin %** = Total Profit / Total Sales
- **Total Orders** = count of Order ID
- **Average Order Value** = Total Sales / Total Orders
- **Average Discount** = average of Discount

[Replace these with the exact formulas or measures from your dashboard.]

## 5. Dashboard preview

![Dashboard](dashboard_supermart.png)

## 6. Key findings

1. **Healthy, steady margin:** Sales are ₹1.50 Cr and profit ₹37.47 lakh, a 25.1% profit margin. The margin stays between 24.6% and 25.5% every year.
2. **Strong growth:** Sales rose from ₹29.76 lakh in 2015 to ₹49.78 lakh in 2018, about 18.7% a year. 2018 was 28.6% above 2017.
3. **Growth comes from more orders, not bigger baskets:** Orders grew 66% (1,993 to 3,312) while the average order value stayed near ₹1,500.
4. **No category is a risk:** Sales are spread evenly across 7 categories, from 13.6% (Oil & Masala) to 15.2% (Eggs, Meat & Fish). Health Drinks and Soft Drinks are the top sub-categories at ₹10.5 lakh and ₹10.3 lakh.
5. **Discounts do not change the margin:** Margin is 24.8% to 25.6% in every discount band from 10% to 35%, so the data shows no profit loss from deeper discounts, and no clear gain either.

Also worth noting: West has 32.1% of sales, East 28.4%, Central 23.2% and South 16.3%. The top city, Kanyakumari, has only 4.7% of sales, so no single city dominates. Noodles and Fish have the highest margin (26.3%), while Chicken and Spices have the lowest (23.8%).

## 7. Recommendations

1. **Grow the average order value.** Orders grew 66% but the basket stayed near ₹1,500. Bundles and cross-sell offers, for example pairing Health Drinks with Biscuits or Cookies, could lift sales without needing more customers.
2. **Test smaller discounts.** The average discount is 22.7%, yet margin is the same at 10-15% and at 31-35%. Run a trial with lower discounts in a few cities. If order volume holds, the business keeps more profit per order.
3. **Promote high-margin sub-categories and review low ones.** Noodles and Fish earn 26.3% margin and Chicken and Spices earn 23.8%. Give shelf space and promotions to the higher-margin items, and check pricing on the lower ones.

[Rewrite these in your own words.]

## 8. How to use the dashboard

[Describe your slicers or filters, for example a year or category selector, and what they update.]

## 9. Limitations

- All orders are from Tamil Nadu, so the results may not apply elsewhere.
- The Region column does not match geography (for example Vellore appears under North), and North has only 1 order, so region figures should be read with care.
- The two date formats in Order Date mean there is no monthly or seasonal analysis.
- The data has no cost, stock or customer ID fields, and only 50 customer names, so customer-level analysis is limited.
- The dashboard describes what happened. It does not forecast future sales.

## Author

**Anmol Kumar**, Data Analyst | [LinkedIn](https://www.linkedin.com/in/anmol-kumar-245493425) | [Portfolio](https://anmolswebiste.lovable.app)
