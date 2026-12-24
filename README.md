# Amazon India Sales Dashboard

**Student:** Mrigakshy Kalita | **Tool used:** Microsoft Excel

## 1. Project overview

Manoj needs a simple management dashboard that he can hand to his manager, Ravi, who does not come from a technical background. The dashboard answers four questions in one place: how the business is performing overall, which categories and products drive it, how many orders are being lost to returns and cancellations, and which payment methods, fulfilment channels and states generate the business.

## 2. Dataset

- **File:** `data/Amazon_Sales_Data_India.xlsx` (original, never edited)
- **10,000 rows and 13 columns** (one row per order).
- Order dates run from 1 Jan 2024 to 30 Aug 2026.
- **Columns:** Order_ID, Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status, Ship_State.
- The brief asked for four sections, and all four are on the dashboard page:
  1. Overall sales and profit performance, with a monthly trend.
  2. Category and product performance, with the Top 10 products.
  3. Order status and revenue loss, with return and cancellation rates.
  4. Payment, fulfilment and state-wise performance.

## 3. Data preparation

- **Checks done:** No missing values in any column, no duplicate Order_IDs, and the data types are correct (numbers for quantity, price, sales and profit; text for category, status, payment, fulfilment and state). I also confirmed that `Total_Sales_INR = Quantity × Unit_Price × (1 − Discount)` holds for every row.
- **Dates:** The `Order_Date` column is kept exactly as received (text in `yyyy-mm-dd` format). I checked that the first date (2024-01-01) and last date (2026-08-30) match the original file.
- **Fields I created** (on the `Data` sheet, as formulas): `Year` (first 4 characters of the date) and `Month_Key` (first 7 characters, for example 2025-03). The `Calc` sheet turns these into month labels such as Mar-25 for the trend chart.
- **How I treated cancelled and returned orders:** I did not delete them, because they show the real revenue picture. Total Sales is the gross value of all orders. In the source data, returned and cancelled orders carry zero profit, so profit is only earned on Delivered and Shipped orders. The value of returned and cancelled orders is reported separately as "Revenue Lost" (₹1.56 Cr, 10.0% of sales).

## 4. KPI definitions

All KPI cards are formulas linked to the `Data` sheet (through the `Calc` sheet). None are typed in, and they change when a dropdown is used.

- **Total Sales** = SUMIFS of `Total_Sales_INR` for the selected Year and Category (all orders).
- **Total Profit** = SUMIFS of `Profit_INR`.
- **Total Orders** = COUNTIFS of rows (each row is one order).
- **Units Sold** = SUMIFS of `Quantity`.
- **Average Order Value** = Total Sales ÷ Total Orders.
- **Profit Margin %** = Total Profit ÷ Total Sales.
- **Return Rate %** = Returned Orders ÷ Total Orders.
- **Cancellation Rate %** = Cancelled Orders ÷ Total Orders.
- **Revenue Lost** = Sales value of Returned orders + Sales value of Cancelled orders.
- Money is shown in rupees with a unit (₹ Cr = crore, ₹ L = lakh); chart axes are in ₹ Lakh.

**Reconciliation with the dataset:** All match a simple sum or count of the source column: Total Sales ₹15,57,89,893.89, Total Profit ₹3,31,67,008.49, 10,000 orders, 24,926 units, 8,147 delivered, 868 shipped, 485 returned and 500 cancelled. I also tested a filter (Year 2025 + Electronics & Mobiles) and it matched the filtered totals from the raw data.

## 5. Dashboard preview

![Dashboard](screenshots/dashboard.png)

A PDF version is available in `screenshots/dashboard.pdf`.

## 6. Key findings

1. **Electronics & Mobiles carries the business.** It gives 79.3% of total sales (₹12.36 Cr of ₹15.58 Cr) and the top 5 products are all from this category. Pantry & Groceries and Beauty together give only 2.9% of sales.
2. **Sales are steady and recovering.** Monthly sales stay between about ₹39 L and ₹64 L. Comparing January to August of each year, 2025 was 1.0% lower than 2024, while 2026 is 7.5% higher than 2025. July 2026 is the best month (₹64.4 L) and April 2025 the weakest (₹38.9 L).
3. **Profit margin is flat at about 21%.** Every category sits between 20.9% and 21.6%, so profit simply follows sales and Electronics gives 79% of the profit as well.
4. **One rupee in ten is lost.** Returned and cancelled orders (985 orders, 9.9% of all orders) are worth ₹1.56 Cr, which is 10.0% of sales. Because these orders earn no profit, the estimated profit given up is about ₹33 L at the 21.3% margin. Electronics accounts for 79% of this lost value.
5. **Payments and fulfilment are concentrated.** UPI brings 50.4% of sales, and Amazon FBA fulfils 69% of sales. Three states (Maharashtra, Karnataka and Delhi) bring 49% of sales. Net Banking has the highest return rate (6.1%) while Cash on Delivery has a low one (3.6%), and Seller Flex has the highest cancellation rate (6.3% against 4.6% for FBA).

## 7. Recommendations

1. **Protect Electronics first, and reduce its returns and cancellations.** Electronics gives 79% of sales and also 79% of the revenue lost to returns and cancellations (₹1.24 Cr). Because its return rate is 5.4% on very high order values (average ₹40,581), even a small improvement saves a lot of revenue, so check product quality, descriptions and delivery for the top 5 electronics products.
2. **Fix the cancellations in Seller Flex orders.** Seller Flex has a 6.3% cancellation rate against 4.6% for Amazon FBA. Moving more orders to FBA, or improving seller dispatch, would bring those orders back into sales.
3. **Grow the weak categories and states with focus, not everywhere.** Pantry & Groceries, Beauty, Kerala and Rajasthan each give only 1–4% of sales at the same margin as the big ones. Targeted offers in the three top states will protect the 49% of sales that comes from there, while small test campaigns in the low states can show whether they are worth more investment.

## 8. How to use the dashboard

- **Year dropdown** (top right): Choose All, 2024, 2025 or 2026. It filters every KPI card and every chart, except the monthly trend, which always shows the full period.
- **Category dropdown** (top right): Choose All or one category. It filters every KPI card, chart and the Key Insights text, including the monthly trend.
- The Key Insights box updates automatically with the selected filters.
- The `Calc` sheet holds all calculations behind the dashboard, and the `Data` sheet holds the order data. Please do not edit them.
- **Insights panel / Recommendations:** It updates with the dropdowns, and the profit-margin line there also reports the gross margin.

## 9. Limitations

- **Limited date coverage:** The analysis is based only on the 10,000 order records available in the supplied dataset, covering 1 January 2024 to 30 August 2026. It may not represent sales performance outside this period.
- **Descriptive analysis only:** The dashboard analyses historical sales, profit, products, order status and business performance. It does not use predictive models or forecasting techniques to estimate future sales or profits.
- **Dependence on supplied profit values:** Profitability analysis uses the `Profit_INR` values provided in the original dataset. The dashboard does not independently calculate or validate profit using detailed cost components such as operating expenses, logistics costs or other business expenses.
- **Limited customer information:** The dataset does not contain customer identifiers or detailed customer-level purchase histories. Therefore, customer segmentation, repeat-purchase behaviour and customer lifetime value cannot be analysed.
- **Limited return information:** Although returned orders are included in the analysis, the dataset does not provide detailed reasons for returns. Therefore, the dashboard can identify return rates but cannot determine the exact causes of product returns.
- **No external business factors:** The analysis is limited to the supplied order data and does not account for external factors such as competitor performance, marketing campaigns, inventory availability or market conditions.
