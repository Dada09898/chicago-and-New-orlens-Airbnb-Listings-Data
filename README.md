📌 README.md — Airbnb Data Analysis & Power BI Dashboard
🏨 Airbnb Data Analytics Dashboard – Chicago vs New Orleans

A complete data cleaning, analysis, and visualization project using Python & Power BI.

📘 Project Overview

This project presents a comprehensive analysis of Airbnb listings across Chicago and New Orleans.
The goal of this project is to clean raw Airbnb data, prepare it for analysis, and create a fully-interactive Power BI Dashboard that highlights key insights about:

Market size

Pricing behavior

Host performance


Room type distribution

Neighbourhood trends

Reviews and demand patterns

This project is ideal for analysts, Airbnb hosts, real-estate researchers, and business decision-makers.

📂 Project Components
✔ 1. Data Cleaning (PDF File Included)

Performed extensive cleaning on the raw Airbnb dataset:

Removed duplicates

Handled missing values

Standardized neighbourhood names

Cleaned price column

Fixed incorrect data types

Removed outliers (0 or negative prices)

Added derived columns (price bucket, host type, cleaned neighbourhood)

📄 Data Cleaning File:
Data Cleaning.pdf

✔ 2. Power BI Dashboard (PDF Image Included)

Interactive dashboard with multiple sections:

KPI Summary

City-wise Listings

Average Price Comparison

Room Type Distribution

Price Bucket Distribution

Top 10 Neighbourhoods

Host Type Analysis

Superhost vs Regular Host

Price vs Reviews Relationship

Neighbourhood Treemap

📄 Dashboard File:
airnb dashboard 1.pdf

✔ 3. Analysis Performed

🟦 City Comparison

Which city has more listings?

How do prices differ between cities?

🟧 Property Insights

Which room types dominate the market?

What neighbourhoods are Airbnb hotspots?

🟩 Pricing Insights

Price distribution across properties

Relationship between price and customer engagement

🟪 Host Insights

Individual vs Professional hosts

Superhost contribution

📊 DAX Measures Used
Total Listings = COUNT('airbnb'[id])

Total Hosts = DISTINCTCOUNT('airbnb'[host_id])

Average Price = AVERAGE('airbnb'[price_clean])

Avg Availability = AVERAGE('airbnb'[availability_365])

Avg Reviews Per Month = AVERAGE('airbnb'[reviews_per_month])

Occupancy Rate =
1 - (AVERAGE('airbnb'[availability_365]) / 365)

Price Bucket = 
SWITCH(
    TRUE(),
    'airbnb'[price_clean] < 50, "<50",
    'airbnb'[price_clean] < 100, "50-100",
    'airbnb'[price_clean] < 200, "100-200",
    'airbnb'[price_clean] < 300, "200-300",
    "300+"
)

🎯 Key Insights
⭐ Market Size

Chicago has more Airbnb listings than New Orleans.

⭐ Property Type

Entire homes dominate the market (~70–80% of listings).

⭐ Pricing Trends

Most listings fall in mid-range prices, showing Airbnb is budget-friendly.

⭐ Host Quality

Superhosts outperform regular hosts in reviews and engagement.

⭐ Demand

Lower-priced properties receive more reviews → higher demand.

🛠 Technologies Used

Power BI Desktop

Python (Pandas, NumPy)

Power Query (M Language)

DAX

Excel/CSV

📁 Files Included in Repository
├── Data Cleaning.pdf
├── airnb dashboard 1.pdf
├── README.md

🚀 How to Use This Project

Download the cleaned dataset (if included).

Open Power BI Desktop.

Load the dataset.

Add DAX measures from this README.

Recreate visuals using the dashboard PDF.

Explore insights and customize.

📢 Conclusion

This project successfully demonstrates:

End-to-end data cleaning

Business-focused visualization

Insight-driven storytelling

Advanced DAX usage

Real-world Airbnb performance comparison

It serves as a strong portfolio project for Data Analysts & BI Developers.

🙋‍♂️ Author

Ankit Kumar Singh
Data Analyst & Visualization Developer
Email: singhkumar50866@gmail.com

Skills: Power BI, SQL, Python, Dashboarding, Analytics
