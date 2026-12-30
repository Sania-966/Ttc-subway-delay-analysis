# TTC Subway Delay Analysis (Power BI)

Where should the TTC focus its effort to reduce the most subway delay minutes? This project looks at 99,781 subway delay incidents from January 2023 to October 2026, by line, station and cause.

**Tools:** Power BI (Power Query, DAX)

## Dashboard

### Overview
<img width="2368" height="1336" alt="image" src="https://github.com/user-attachments/assets/683fec6f-a13b-4820-94ca-b16694677cdc" />


### Where and Why
<img width="2348" height="1330" alt="image" src="https://github.com/user-attachments/assets/12953207-4b33-451b-af7f-355e674cba09" />


## Key findings

- **Total:** 274,115 delay minutes, roughly 196 minutes a day.
- **Lines:** Line 1 lost the most time (148,867 minutes, 54.3%), followed by Line 2 (109,450 minutes, 39.9%).
- **Stations:** Bloor-Yonge had the most delay minutes (12,411), followed by Kennedy (9,340) and Kipling (8,914).
- **Causes:** Disorderly patrons were the largest known cause (30,900 minutes, 11.3%).
- **2026:** January to October was up 5.0% on the same months of 2025, mainly because of January. 46% of January's delay minutes were linked to snow, ice and weather. March to October was almost the same as 2025 (down 0.4%).

## Recommendations

1. **Start with Bloor-Yonge.** It lost the most delay minutes, and riders change between Lines 1 and 2 there.
2. **Respond faster to rider incidents.** The top three known causes all involve riders or security, and add up to about 24% of delay minutes.
3. **Record data consistently.** Some delay codes don't match the code description file, and station names are spelled in different ways.

## What I did

- Combined the yearly subway files into one table (100,098 rows) and cleaned it to 99,781 rows
- Matched delay codes to their descriptions
- Grouped the different spellings of each line and of the main stations
- Built a calendar table and DAX measures for totals, averages, year-over-year and month-over-month change

## Limitations

- 23.7% of delay minutes are labelled "Unknown" because their codes don't match the code description file. This doesn't mean the TTC doesn't know the cause.
- Only the main spellings of Kennedy, Kipling, Eglinton and Bloor-Yonge were grouped, so station totals are approximate.
- The data has no trip or rider counts, so a line with more delay minutes isn't necessarily run worse.

## Files

| File | What it is |
|---|---|
| [TTC_Case_Study.pdf](TTC_Case_Study.pdf) | Full case study, including the cleaning log and DAX formulas |
| [TTC_Dashboard.pdf](TTC_Dashboard.pdf) | Both dashboard pages |
| [TTC_Delays.pbix](TTC_Delays.pbix) | Power BI file (opens in Power BI Desktop) |

## Data source

[TTC Subway Delay Data](https://open.toronto.ca/dataset/ttc-subway-delay-data/), City of Toronto Open Data. Contains information licensed under the Open Government Licence – Toronto.

This is a practice project using public data. It is not affiliated with the TTC.
