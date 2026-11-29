# Hi, I'm Brandon Means 👋
### Data Analyst · SQL · Python · R · Excel · Tableau

I turn messy business data into clear answers that managers can act on. Before analytics, I spent 13 years in operations management with Papa John's, running 7 stores and about $8M in annual sales, and I now work in hotel operations in the Florida Keys. My projects use real public data to answer questions that hospitality and tourism businesses face.

**Google Data Analytics Professional Certificate** (2024)

---

## Projects

### 1. Florida Keys Tourism 2015–2026: Decline or Shift?
**SQL (BigQuery) · Python · Tableau**
Is Keys tourism declining or shifting? I cleaned 10 years of bed tax, hotel performance, airport/cruise arrivals and visitor survey data with Python, loaded it into BigQuery and analyzed it with SQL.
- After inflation, spending is flat, not collapsing. The real changes are in how visitors arrive and how long they stay
- Key West overnight spending tracks air arrivals (r = 0.94), not cruise passengers (r = 0.11)
- Islamorada outperformed the Keys in 2026, with hotel revenue per available room up 21%

[GitHub repo](https://github.com/brandonlmeans/florida-keys-tourism-analysis) · [Interactive dashboard](https://public.tableau.com/app/profile/brandon.means/viz/FloridaKeysTourism2015-2026DeclineorShift/FloridaKeysTourism2015-2026DeclineorShift)

### 2. Who Can Afford to Work in the Keys? Hospitality Staffing in Islamorada
**Python (pandas, matplotlib) · Tableau**
Why can't Keys hotels and restaurants find staff? I combined BLS jobs and wages, HUD rents and FRED labor data for Monroe County and compared it with Miami-Dade.
- A 1-bedroom costs 55% of average restaurant pay; affordable is 30%
- Hospitality jobs hit a record with unemployment under 3%, so there's almost no one left to hire
- Keys and Miami hotel hiring move together (r = 0.83), but Miami now pays hotel workers more for about the same rent

[GitHub repo](https://github.com/brandonlmeans/islamorada-hospitality-staffing) · [Interactive dashboard](https://public.tableau.com/app/profile/brandon.means/viz/IslamoradaHospitalityStaffingWhoCanAffordtoWorkintheKeys/WhoCanAffordtoWorkintheKeysIslamoradaHospitalityStaffing)

### 3. Keeping Guests In-House: What Drives Resort Dining and Repeat Stays
**R (tidyverse, ggplot2) · logistic regression · Tableau**
Which resort guests buy dining packages, stay longer and come back? I analyzed 28,242 real completed stays and modeled dining package purchases with logistic regression.
- Stays of 5+ nights buy dining packages at about 3× the rate of 1–2 night stays
- Group bookings have 4.3× the odds of online-agency bookings; families 1.7×
- Only 5% of stays are repeat guests, and most are short business trips

[GitHub repo](https://github.com/brandonlmeans/resort-guest-spending-analysis) · [Interactive dashboard](https://public.tableau.com/app/profile/brandon.means/viz/KeepingGuestsIn-HouseResortGuestSpendingAnalysis/KeepingGuestsIn-HouseWhatDrivesResortDiningPackagesandRepeatStays)

### 4. Restaurant P&L Benchmarking: What Separates Profitable Restaurants
**Python · Excel (live-formula P&L model) · Tableau · SEC EDGAR**
What does a healthy restaurant P&L look like? I parsed 99 years of restaurant-level P&Ls from the 10-K filings of 9 public chains and built an Excel model of a 150-seat restaurant with scenarios, sensitivity tables and break-even.
- The median chain keeps 17.8% of sales after food, labor, occupancy and other restaurant costs
- Labor is what separates high and low margins (r = −0.78); food cost barely matters (r = 0.23)
- Since 2019 wages rose 38% vs 34% for menu prices, yet most chains still lowered labor as a share of sales

[GitHub repo](https://github.com/brandonlmeans/restaurant-pl-benchmarking) · [Interactive dashboard](https://public.tableau.com/app/profile/brandon.means/viz/RestaurantPLBenchmarkingWhatSeparatesProfitableRestaurants/RestaurantPLBenchmarkingWhatSeparatesProfitableRestaurants9publicchainsSEC10-Kdata) · [Excel model](https://github.com/brandonlmeans/restaurant-pl-benchmarking/blob/main/model/Restaurant_PL_Model.xlsx)

---

## Skills
| Area | Tools |
|---|---|
| Querying & data sources | SQL, Google BigQuery, SEC EDGAR, BLS/FRED APIs |
| Programming | Python (pandas, matplotlib), R (tidyverse, ggplot2, broom) |
| Visualization & modeling | Tableau Public, Excel (financial models, scenarios, sensitivity tables), matplotlib, ggplot2 |
| Analysis | Data cleaning, data validation, correlation, logistic regression, inflation adjustment, KPI analysis |
| Business | P&L analysis, restaurant benchmarking, operations and labor management, hospitality and food & beverage |

## Contact
📧 Brandon.L.Means@gmail.com · [Tableau Public](https://public.tableau.com/app/profile/brandon.means)
