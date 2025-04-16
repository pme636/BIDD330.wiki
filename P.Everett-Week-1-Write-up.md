P. Everett
April 15, 2025

Power BI Dashboard
Covid and Unemployment

There are several steps to begin building the dashboard. These would include pulling the data in from the SQL Server, creating the relationships, creating the measures and then the actual creation of the dashboard. 
The first step is to open Power BI and begin with a blank report. The next step is to pull the data in from the source, in this case it would be uwc-studentsql.continuum.uw.edu\uwcbiddsql for the SQL server using the appropriate login and password. The data is coming from the Black_Unemployment database. The only tables that need to be brought in are the following: DimCountry, DimState, DimCountry, FactUnemployment and a view vw_Fact_Covid_2023.

 
![image](https://github.com/user-attachments/assets/506287cb-6170-4764-ac90-f41b01e4cbb0)

The next step would be to create relationships for the data. For this data set I used the view to DimCountry, DimState and then the FactUnemployment table was joined to DimState and DimDate. 

![image](https://github.com/user-attachments/assets/5f0d354f-61af-4adb-9e36-07d4f05b0b3c)

Once the relationships were built, I began building the measures to provide the insights requested for the dashboard. This involves using DAX for the language to create the measures. 

![image](https://github.com/user-attachments/assets/498d6e7c-5205-4781-a1e8-093bf81e2370)

Now the next step is to build the actual dashboard. I did watch several videos to assist with the building as some of the interface with Power Bi is not necessarily intuitive. For example, finding the formatting option for the filters/slicers was easily found once I watched a video. 

![image](https://github.com/user-attachments/assets/ed13b1a8-3a03-41e7-864d-69146e8415b1)

After completing the dashboard I published to the Power BI Service. 
The link [Dashboard](https://app.powerbi.com/groups/777f92d5-bef3-4145-92de-7ca2a66d192b/reports/aaae1072-2f14-49e3-8934-6762bf8c9c96/b20e7b888ef553b28774?experience=power-bi)
