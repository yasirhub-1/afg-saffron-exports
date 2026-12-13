# Afghanistan saffron exports, 2015-2019
**Author:** Muhammad Yasir

Analysis of Afghanistan's exports of saffron (HS 091020) using UN Comtrade data, with a mirror-data reliability check and an interactive Tableau Public dashboard.

**Period covered: 2015-2019 only.** All findings reflect that period.

## Dashboards (Tableau Public)
- Dashboard A, exports overview: https://public.tableau.com/app/profile/muhammad.yasir6432/viz/Afghanistansaffronexports2015-2019/A_Overview/
- Dashboard B, mirror check (second tab of the same workbook): https://public.tableau.com/app/profile/muhammad.yasir6432/viz/Afghanistansaffronexports2015-2019/B_Mirror/

![Dashboard A](visuals/dashboard_A_tableau.png.png)
![Dashboard B](visuals/dashboard_B_tableau.png.png)

## Key findings
- Export value grew from 3.3 to 26.4 million US$ (CAGR 68.1%), and quantity from 2.2 to 33.6 tonnes. Most of the growth came in 2017-2018.
- Exports are highly concentrated. India and Saudi Arabia took 92.6-95.7% of value in 2017-2019. The number of markets doubled (12 to 25), but the new markets were tiny, so HHI stayed between 3,626 and 5,494.
- Unit value (value / quantity, not a market price) fell by roughly 42-48% from 2015 to 2019, in India, Saudi Arabia and the UAE.
- Mirror check: on matched country-years, importers' reported values were 3.9 and 4.5 times Afghanistan's in 2015 and 2016, but only 1.1 times in 2019. India drives most of the early gap. The data cannot show which source is closer to the truth.

## Method in brief
1. Raw UN Comtrade files are kept unchanged in `data/raw`.
2. Cleaning separates the World total row from partner rows (summing both would double count), stores the HS code as text, and flags two partner rows with implausibly low unit values (United Kingdom 2017, Uzbekistan 2019) instead of deleting them.
3. Shares and HHI use partner rows only. Mirror comparison uses matched country-years only, with the valuation basis (CIF or FOB) labelled.
4. An optional log-log regression on 73 matched pairs gives a slope of 0.81 (R-squared 0.63); it shows the sources move together, not that they agree.

## Limitations
- Only five years of data, and small quantities make some unit values noisy.
- Exports are valued FOB and imports mostly CIF, so some mirror gap is expected.
- Two partner rows were flagged and not corrected. Their cause is unknown.
- Mirror data cover 26 of 34 export destinations. Countries with no mirror reporter, such as China, cannot be checked.
- The data cannot explain why unit values fell or why the sources diverge in 2015-2017.

## Project structure
```
data/raw/        original Comtrade downloads (unchanged)
data/cleaned/    cleaned world, partner and mirror files
notebooks/       01_inspect_data, 02_clean_data, 03_analysis, 04_mirror_data, 05_visuals
output/          summary tables 1-9 and the Tableau input file
visuals/         charts and dashboard images
requirements.txt Python packages
```

## How to reproduce
```
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
Then run the notebooks in numerical order. Python 3.15.2 was used.

## Data source
UN Comtrade (comtradeplus.un.org): reporter Afghanistan, exports, HS 091020, 2015-2019, plus importers' reports (partner Afghanistan) for the mirror comparison.