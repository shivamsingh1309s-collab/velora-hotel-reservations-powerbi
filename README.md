# velora-hotel-reservations-powerbi
Power BI dashboard analyzing 5,000 hotel reservations: bookings, cancellations, booking channels, loyalty levels and lead time. Built with Power Query and DAX.
# Velora Hotel Reservations: Power BI Dashboard

An interactive Power BI dashboard that analyzes hotel reservation data: booking volume, cancellations, booking channels, loyalty levels and how far in advance guests book.

## About this project

I built this dashboard by following Chandoo's [Power BI Real-time Dashboard Masterclass](https://www.youtube.com/live/qjzjYurmb5s) and using the sample file from the session. I used it to practice data prep in Power Query, writing DAX measures and designing a report layout.

## Dataset

- **5,000 reservations** (Excel, one table)
- Stay dates from **Sep 2024 to early Nov 2024**
- Columns: Booking ID, Booking Date, Booking Channel, Loyalty Level, Status (Modified / Cancelled / Committed), Stay Date, Number of nights, Room Rate

## Tech stack

- **Power Query** for cleaning and shaping the data
- **DAX** for measures: Booking Count, Total Room Nights, Total Revenue, Avg. Room Rate, Cancellation %
- **Power BI Desktop** for the report design, custom background and slicers

## Dashboard

![Dashboard](dashboard.png.png)

The report includes:
- KPI cards: bookings, room nights, revenue, average room rate and cancellation %
- Booking trend by stay date, with a date slicer
- Bookings by day of week
- Bookings by loyalty level
- Bookings by how far in advance they were made (lead-time buckets)
- Channel by loyalty level table

## Key insights

- **28.7% of bookings were cancelled.** Cancellation rate is a major factor in revenue forecasting for this hotel.
- **Cancellations vary a lot by channel.** GDS (36.1%) and Velora.com (36.0%) are highest, while bookings made at the hotel are lowest (14.7%).
- **Booking early means higher cancellation risk.** Bookings made 0–7 days ahead cancel 14.7% of the time, versus 51.8% for bookings made 91–180 days ahead.
- **Half of all bookings are last-minute.** The median booking is made just 7 days before the stay.
- **Thursday is the busiest stay day** (802 bookings) and **Sunday the quietest** (627).
- **Non-members make up about 41% of bookings** (2,038 of 5,000), so loyalty enrollment is a clear opportunity.
- **Data quality note:** 105 bookings have a room rate of 0, which could be comps or missing data and would be worth checking with the source.

## How to use

1. Download `velora_hotel_reservation.pbix` and `reservations.xlsx`
2. Open the `.pbix` in Power BI Desktop
3. If it asks, go to Transform data > Data source settings and point it to your local copy of `reservations.xlsx`

## Credits

Dashboard design and dataset based on the masterclass by [Chandoo](https://www.youtube.com/live/qjzjYurmb5s).

## What I'd improve next

- Add a revenue-at-risk view (revenue from bookings likely to cancel)
- Add a second page for channel and loyalty profitability
- Add a Power Query step to flag zero-rate bookings
