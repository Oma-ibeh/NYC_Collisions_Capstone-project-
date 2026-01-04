# NYC Collisions Capstone Project

NYC Collisions Capstone Project analyzes NYPD-reported motor vehicle collisions from January to August 2020. Using Power BI, the project explores accident trends by month, day, and hour, identifies high-risk streets, and examines key contributing factors, including fatal accidents.

## Overview
This project focuses on understanding when and where motor vehicle collisions occur most frequently in New York City and the factors contributing to these incidents.

## Dataset
- Source: NYC Open Data  
- Key Fields:
  - Date and Time
  - Borough and Street Name
  - Vehicle 1 Contributing Factor
  - Number of Persons Injured
  - Number of Persons Killed
  - Pedestrian, Motorist, and Cyclist Involvement

## Methodology
- Cleaned and transformed data in Power BI
- Handled missing values for street names, boroughs, and contributing factors
- Created calculated columns for:
  - Month
  - Day of Week
  - Hour of Day
  - Fatal Accident flag
- Built DAX measures for:
  - Total Collisions
  - Fatal Accidents
  - Total Injuries

## Analysis Questions
1. What percentage of total accidents occurred each month, and are there seasonal patterns?
2. How do accident frequencies vary by day of week and hour of day?
3. Which streets recorded the highest number of accidents?
4. What were the most common contributing factors to collisions, including fatal accidents?

## Tools Used
- Power BI
- DAX
- Power Query

## Key Insights
- Accident frequency varied across months, with higher occurrences during summer months.
- Accidents were more common on specific days of the week and during evening hours.
- A small number of streets accounted for a disproportionately high number of collisions.
- Driver-related factors were the most common contributing causes of accidents.
