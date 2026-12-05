# Dubai Real Estate: Price Trends and Rental Yields

## Goal
Find out how Dubai property prices changed from 2015 to March 2023,
and which areas give the best rental return.

## Data
- Sales: Dubai Land Department transactions (Kaggle: "Dubai Real
  Estate Transactions Dataset", Dubai Pulse open data). About 307,000
  sales after cleaning.
- Rent: Kaggle "Dubai Real Estate Goldmine, UAE Rental Market Data".
  About 26,000 Dubai apartment listings with yearly asking rents.
  Source: Kaggle dataset by Azhar Saleem (property listing data).

## Method
- Excel Power Query: kept sales only, flats and villas, 2015 onward.
- Removed prices below AED 100,000 and below AED 300 per sq ft
  (likely part-payments or errors), and sizes under 20 sq m.
- Added price per sq ft and year; analysed with PivotTables.
- Yield % = rent per sq ft / price per sq ft x 100.

## Findings
1. Existing-property prices fell about 25% from 2015 to 2020, then
   recovered about 49% by Q1 2023.
2. Off-plan prices held steady until 2020, then rose about 36% by 2022.
3. The off-plan premium peaked near 46% in 2020.
4. Cheaper areas give the highest yields: Dubai Sports City, Silicon
   Oasis, International City and JVC are near 12%; Palm Jumeirah and
   Dubai Marina are near 8%.

## Limits
- 2023 data covers January to March only.
- Rents are early-2024 asking rents; prices are 2022 to Q1 2023.
  Yields are approximate; use them to compare areas, not as exact returns.
- Some area-name matches between the files are assumed (for example
  Hadaeq Sheikh Mohammed Bin Rashid = Dubai Hills Estate).
- Averages mix flats and villas; they are not adjusted for size or age.

## Charts
![Top areas by price](top_areas_price.png)
![Yearly price trend](yearly_price_trend.png)
![Existing vs off-plan](existing_vs_offplan.png)
![Rental yield by area](rental_yield_by_area.png)
