# Hospital Appointment No-Show Analysis — SQL + Excel

![Hospital Dashboard](dashboard.png)

## About the Project
This project finds how many patients come for their hospital appointment and how many miss it, and which factors are linked with missing appointments.

## Data
- Brazil public hospital appointment data
- 110,527 appointments
- No-show = Yes means the patient did not come. No means the patient came.

## Tools Used
- SQL for calculations
- Excel for the dashboard, using COUNTIF, COUNTIFS, PivotTable and charts

## Key Numbers
- Total appointments: 110,527
- Total no-shows: 22,319
- Overall no-show rate: 20.19% (about 20 out of 100 patients did not come)
- Age 18–39 missed most: 23.27%
- Age 60+ missed least: 15.31%

## Key Insights
1. Longer waiting time means more no-shows. Same-day waiting had 4.65% no-show, but 8–30 days waiting had 33%.
2. Young patients (18–39) miss appointments most.
3. The SMS group had a higher no-show rate (27.57% vs 16.70%), but this does not prove SMS reminders are harmful. SMS was probably sent for appointments booked many days before, and long waiting itself increases no-show.

## Files
- `Hospital-No-Show-Dashboard.xlsx` — Excel dashboard
- `dashboard.png` — dashboard preview
- `hospital-sql-queries.md` — SQL queries and results

## Limitation
This is Brazil public data from 2016, so results may differ in another hospital or country.
