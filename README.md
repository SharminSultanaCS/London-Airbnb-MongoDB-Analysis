# London Airbnb listings | Prices, location and availability

**Sharmin Sultana · Rowan University · Big Data Tools and Techniques · Fall 2026**

How much does a typical London listing cost per night, and how does that change by area and room type? I used the [Inside Airbnb London summary file](https://insideairbnb.com/get-the-data/) to compare advertised prices. These figures describe listings, not completed bookings.

## Why MongoDB?

Each CSV row maps to a document. MongoDB Atlas lets me keep the raw records, cleaned listings and smaller summaries in separate collections. I can group and count documents on the server with PyMongo, then use pandas and Matplotlib to explore the results. I chose Airbnb because a traveller can use these comparisons to set a budget.

## Reproduce the analysis

1. Download London’s summary `listings.csv` from Inside Airbnb. Save it as `data/listings.csv`. The original snapshot has 91,954 rows and 19 fields. The exact snapshot date was not recorded. A newer download may give different results.
2. Use an Atlas account with read and write access to a dedicated empty `Airbnb_Final_Project` database and allow your computer to connect.
3. From this folder run `python -m pip install -r requirements.txt`, then `python -m jupyter notebook`.
4. Open [Airbnb_Analysis.ipynb](Airbnb_Analysis.ipynb) and run the cells in order. Enter the MongoDB URI only in the hidden prompt. Keep credentials out of GitHub.
5. Check the last table and the six PNGs in `charts/`. Bronze and Silver skip nonempty collections. For a different dataset or an interrupted import, use a fresh database name in the connection cell.

## Results from the original run

| Collection | Documents |
|---|---:|
| bronze_raw | 91,954 |
| silver_cleaned | 59,905 |
| gold_neighbourhood | 33 |
| gold_room_type | 4 |
| gold_availability | 33 |

Westminster leads with 7,960 priced listings, followed by Kensington and Chelsea with 4,652. The ten areas together account for 37,356 of 59,905 listings (62.36%).

Westminster averaged £414.95 per night. The City of London ranked third at £340.62 despite having only 502 priced listings. A high average price can occur even in an area with relatively few listings.

Entire homes and apartments accounted for 40,521 listings (67.64%). Private rooms accounted for 19,085 (31.86%). Shared and hotel rooms together made up just 0.50%.

Entire homes averaged £308.57 per night, £186.49 more than private rooms. Shared rooms had the lowest mean at £74.35, based on just 165 listings.

Havering averaged 275.62 available days over the next 365 days, followed by Hillingdon at 272.41. Hosts can block dates, so the remaining days cannot be counted as bookings.

The mean (£248.41) was £73.41 above the median (£175). The high end reaches £75,000. The chart stops at the 99th percentile for readability. The summary statistics include all priced listings.

## Conclusion and limitations

For a first estimate of a typical nightly price, I would use **£175**, the median, because a few unusually high prices pull up the mean. Room type and location also matter when setting a budget.

About 34.85% of source listings lacked prices. If those listings differ from the rest, these results may not represent all of London. This snapshot cannot establish seasonal trends, occupancy or rental income.

![Average price by room type](charts/room_price.png)
