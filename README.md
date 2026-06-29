
					# Introduction to the Cyclistic Bike Share Case Study

				**(A Project for Google Data Analytics Professional Certification)**

## Project Overview

This project was done as part of the Google Data Analytics Professional Certificate Capstone.
The objective of the analysis is to analyze how do Annual members and Casual riders use Cyclistic bikes in different ways, conducting data driven recommendations based on the findings to increase Annual memberships.
This project uses the Google Data Analytics Process (Ask, Prepare, Process, Analyze, Share, Act) to generate insights into driving business for Cyclistic using twelve months of historical Cyclistic trip data from January 2023 through December 2023.

## Business Problem

The marketing team at Cyclistic concluded that annual members are more profitable than casual riders. So the company wants to learn:
What is the difference between annual members and casual riders bikes usage at Cyclistic?
I formulated the key outputs of this analysis to facilitate membership conversion features and ultimately support long-term business growth.

## Project Objectives

Historical Trip Data: Understand what riders are doing
Having grass is better than not having it!
Analyze riding behaviors and trends.
Generate actionable business recommendations.
Communicate Insights with visualizations and Business reporting

## Dataset Source

Cyclistic (Divvy) Historical Trip Data

## Time Period

January 2023 – December 2023

## Dataset Size

5,719,877 ride records
12 monthly datasets combined

## Key Variables

Ride ID
Rideable Type
Started At
Ended At
Start Station Name
End Station Name
Rider Type (Member vs Casual)

## Tools and Technologies

Python
Pandas
NumPy
Matplotlib
Seaborn
Google Colab
GitHub

## Data Cleaning Process

The following steps were performed:
    • Date fields are converted to datetime
    • Created ride length variable
    • Created day-of-week variable
    • Created month variable
    • Removed invalid ride durations
    • Removed duplicate records
    • Assessed missing values

## Key Findings

1. Casual Riders Take Longer Trips Casual Riders
Average ride lengths of 21.24 minutes For annual members: Average ride length12.37 minutes. This indicates that leisure and recreation are the main driving forces for general riders in using bikes.

2.	Annual Members Generate More Rides
Members, on the other hand, take a lot more rides over the course of a year (the details are sorted out in terms of number of rides) and have predictably high usage.

3.	Members Ride More During Weekdays
Average number of trips per weekday: Annual members show high weekend trip patterns, evidence of a commuter style.

4.	Casual Riders Prefer Weekends
Some of the most active days for casual riders are Saturdays and Sundays, which indicates a recreational or tourismbased market.

5.	Summer Season Is the Peak Riding Tiempo
In particular, ridership spikes in the warmer months (June to August).

6.	Electric Bikes Are Highly Popular
Both rider groups strongly favor electric bikes.

7.	Rider Groups Use Different Locations
Casual riders often begin trips in high traffic tourist locations, parks and prime waterfront real estate; permanent members stick to residential → commercial cores.

## Visualizations

    • The project have these visualizations:
    • Rider Type Average Length of Ride
    • Total Rides by Rider Type
    • Rides by Day of Week
    • Monthly Ride Trends
    • Bike Type Usage
    • The start stations of the best players – Casual Riders
    • Average Ride Length by Month

## Business Recommendations

**Recommendation 1**  
Membership offers for frequent casual riders on launch weekend.

**Recommendation 2**  
Run summer membership conversion campaigns in high riding months.

**Recommendation 3**  
Market memberships at tourist and recreation sites.

**Recommendation 4**  
Offer electric-bike membership incentives.

**Recommendation 5**  
Develop short-term trial membership programs.

**Recommendation 6**  
Target frequent casual riders with customized marketing campaigns

## Project Structure

```
Cyclistic-Bike-Share-Case-Study

├── README.md
├── Cyclistic_Analysis_Final. ipynb
├── Cyclistic_Case_Study_Report. pdf
├── charts/
│ ├── figure1_avg_ride_length. png
│ ├── figure2_total_rides. png
│ ├── figure3_day_of_week. png
│ ├── figure4_monthly_trends. png
│ ├── figure5_bike_type. png
│ ├── figure6_top_stations. png
│ └── figure7_ride_length_month. png
│
└── data_source_information. txt
```

## Google Data Analytics Framework

This project is using Google’s six-step data analysis process:
Ask
Prepare
Process
Analyze
Share
Act

## Author

**Dr. Sreepati Das 
**MBA | M.Com | PhD  
**Google Data Analytics Professional Certificate  

LinkedIn: https://linkedin.com/in/sreepati-das-257930169  

Research Interests:  
Data Analytics  
Business Intelligence  
Financial Analysis  
Accounting Analytics  
Educational Technology

## License

For educational purposes and portfolio-related stuff only, this project is made.  
Dataset ownership: Cyclistic/Divvy data providers
