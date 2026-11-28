# Ghana's Interest Rates and the Cedi, 2019 to 2026

**Did the market lead the Bank of Ghana?** A four-page Power BI dashboard comparing the Bank of Ghana (BoG) policy rate with Treasury bill rates and the cedi exchange rate, January 2019 to November 2026.

![Overview page](images/01_overview.png)

## Business question

How have Ghana's policy rate, short-term market rates and the cedi moved relative to each other since 2019, and who moved first: the central bank or the market?

## Key findings

1. **The policy cycle was sharp.** The policy rate rose from 14.5% in January 2022 to a 30% peak in mid-2023, then eased to 14% by March 2026 and to 11% in November 2026.
2. **The market was usually below the policy rate.** The 91-day T-bill rate was *above* the policy rate in only 12 of 95 months. Nine of those months run from June 2022 to February 2023, when the gap reached about 8.5 percentage points (December 2022).
3. **The 2025 to 2026 gap is larger and longer than the 2022 overshoot.** The 91-day rate fell as much as about 14.7 points below the policy rate (August 2025). By October 2026 it was about 4.6% against a 14% policy rate. When the BoG cut the policy rate to 11% on 18 November 2026, it said market rates had been trading below the policy rate, so the effective stance was already lower than announced (press reports of the MPC announcement).
4. **The yield curve inverted for one month only.** The 364-day rate was below the 91-day rate in February 2023 (about 0.76 points). The curve then steepened to a peak slope of about 7.4 points in April 2023 and was still about 5 points steep in November 2026.
5. **The cedi was highly unstable in 2022.** The monthly average rate moved from 4.89 to 11.69 cedis per US dollar between January 2019 and October 2026. The largest monthly rise was about 28% (October 2022), followed by a fall of about 23% in December 2022. Year-on-year change peaked near 121% (November 2022), and 12-month volatility peaked at about 12% (February 2023).

*"Market moved first" describes timing, not cause. This project does not claim that one variable drove another.*

## Dashboard pages

| Page | What it shows |
|---|---|
| **Overview** | Policy rate against 91, 182 and 364-day T-bill rates, with headline values and a year slicer |
| **Policy vs market** | The spread between the 91-day T-bill rate and the policy rate, coloured by whether the market sat above or below |
| **Yield curve** | The three bill rates and the 364-day minus 91-day slope, with the months of inversion |
| **The cedi** | Cedi per USD, GBP and EUR, year-on-year change and 12-month volatility |

![Policy vs market](images/02_policy_vs_market.png)
![Yield curve](images/03_yield_curve.png)
![The cedi](images/04_the_cedi.png)

## Data sources

All data comes from Bank of Ghana (BoG) web pages. Raw files are kept unedited in `data/raw/`.

| File | Content | Coverage used |
|---|---|---|
| `Historical_Policy_Rate_Decisions__3_.xlsx` | MPC decisions and effective dates | 2002 to Sep 2026, plus the Nov 2026 decision added in Power Query (used from 2019) |
| `Treasury_Bill_Rates.xlsx` | Weekly auction results for bills, notes and bonds | 91, 182 and 364-day bills, Jan 2019 to Nov 2026 |
| `Monthly_Exchange_Rates.xlsx` | Interbank rates, USD, GBP, EUR | Monthly averages, Jan 2019 to Oct 2026 |
| `Monthly_Interest_Rates.xlsx` | Lending and deposit rates | Collected but **not used** (see limitations) |

Source pages:
- Policy rate: https://www.bog.gov.gh/monetary-policy/policy-rate-trends/
- Treasury bill rates: https://www.bog.gov.gh/treasury-and-the-markets/treasury-bill-rates/
- Exchange rates: https://www.bog.gov.gh/monetary-policy/exchange-rate/
- Interest rates (not used): https://www.bog.gov.gh/economic-data/interest-rates/

Download dates:
- Policy rate and Treasury bill rates: 11 November 2026
- Exchange rates and interest rates: 27 November 2026

## Method

**Power Query**
- Policy rate: converted text dates to dates and forward-filled the stepped rate to every month, using the rate in force at month-end. The BoG's published table lists Meeting 127 (24 to 26 Nov 2025) with an effective date of 18 Sep 2025, which is before the meeting took place, so I treated it as effective on 26 Nov 2025 (the last day of the meeting). This correction does not change any headline figure. The downloaded table ends at the September 2026 meeting (14%). The 133rd MPC decision (16 to 18 Nov 2026, 14% to 11%) was added as an extra row in Power Query from press reports of the announcement, treated as effective 18 Nov 2026; check the BoG table for the official effective date.
- T-bills: kept the 91, 182 and 364-day bills, removed exact duplicate rows (the 10 Feb 2025 auction appears twice for the 91 and 182-day bills), and averaged weekly auction rates into monthly values.
- Exchange rates: kept monthly averages, unpivoted the month columns, and built dates from year and month.

**Data model**: a star schema with a monthly `DimDate` table linked one-to-many to `FactRates` and `FactFX`.

![Data model](images/05_data_model.png)

**DAX measures**: policy and T-bill rates, spread (91-day minus policy), curve slope (364-day minus 91-day), month-on-month and year-on-year change, 12-month volatility, and month counts. The date table has one row per month, so year-on-year and month-on-month use `EDATE` with `ALL`, not the built-in time-intelligence functions.

## Limitations

- **No inflation data**, so no real (inflation-adjusted) rates or analysis of whether savers beat inflation.
- **No lending-rate or GSE index analysis.** The lending-rate file stopped in April 2023, and no usable GSE history was found.
- **Window starts in 2019** because the exchange rate data starts then.
- **Exchange rates end in October 2026**; policy rate and T-bills run to November 2026.
- **November 2026 is a partial month.** The T-bill data ends on 9 November 2026, so the November T-bill average rests on the month's first auctions only.
- **Association, not causation.** The link between T-bill rates and the cedi was weak, so it is not presented as a finding.
- **Monthly averages** smooth out within-month movements, especially for the weekly T-bill auctions and the cedi.

## Tools

Power BI Desktop, Power Query (M), DAX, Excel, Git and GitHub.

## Repository structure

```
data/raw/        original files, unedited
data/cleaned/    (reserved for cleaned exports)
dashboards/      ghana_rates_cedi.pbix
images/          dashboard and model screenshots
```

## How to open

Download `dashboards/ghana_rates_cedi.pbix` and open it in Power BI Desktop. If the data does not load, point the queries to the files in `data/raw/` (**Home > Transform data > Data source settings**).

## Author

**Prince Tackie** | [LinkedIn](https://www.linkedin.com/in/prince-tackie-2b440a3b0)
